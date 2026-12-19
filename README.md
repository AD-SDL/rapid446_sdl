# rapid446_sdl

Docker-compose deployment of the RAPID-446 self-driving lab on MADSci v0.8.
Brings up seven managers (lab, event, experiment, resource, data, workcell,
location) plus the seven node containers that live on the lab host
(`grimm.cels.anl.gov`).

```bash
docker compose up -d        # bring the whole lab up
docker compose ps           # check status
docker compose logs -f      # tail logs
```

The five suestorm-hosted nodes (hidex, bmg, two inheco, biometra) are managed
on their own host and just referenced by URL from `settings.yaml`.

---

## Layout

```
rapid446_sdl/
├── compose.yaml             # top-level — includes the three docker/ files
├── compose.simulation.yaml  # top-level — the simulated stack (see below)
├── settings.yaml            # SHARED lab defaults  (tracked)
├── settings.simulation.yaml # lab defaults for simulation (localhost URLs)
├── .env                     # SHARED secrets       (gitignored)
├── nodes/
│   └── <node_name>/
│       ├── node.settings.yaml   # per-node defaults (tracked)
│       └── node.env             # per-node overrides/secrets (gitignored)
├── nodes_sim/
│   └── <node_name>/
│       └── node.settings.yaml   # per-node defaults for simulated nodes
├── docker/
│   ├── compose.infra.yaml       # FerretDB / Valkey / Postgres x2
│   ├── compose.managers.yaml    # 7 managers
│   ├── grimm_nodes.compose.yaml # 7 node services on grimm
│   └── compose.simulation.yaml  # simulated managers + nodes
└── .madsci/                 # runtime state (gitignored) — DBs, registry,
                             # datapoints, backups
                             # (.madsci_sim/ for the simulated stack)
```

---

## Changing or overriding a config value

Configuration is layered. Where you put a value depends on two questions:
**is it a default that should ship with the lab, or a local override?** and
**does it apply to the whole lab, or to one node?**

|                       | Shared (whole lab)        | Per-node                                    |
| --------------------- | ------------------------- | ------------------------------------------- |
| **Default**           | `settings.yaml` (tracked) | `nodes/<name>/node.settings.yaml` (tracked) |
| **Override / secret** | `.env` (gitignored)       | `nodes/<name>/node.env` (gitignored)        |

Pydantic-settings merges all four sources at startup. **Highest precedence
wins**, in this order:

1. Process env vars (compose `environment:` blocks, host env)
2. `nodes/<name>/node.env`            ← per-node override / secret
3. `.env` (repo root)                 ← shared override / secret
4. `nodes/<name>/node.settings.yaml`  ← per-node committed default
5. `settings.yaml` (repo root)        ← shared committed default

The walk-up discovery is what makes this work: each node container starts
with `MADSCI_SETTINGS_DIR=/home/madsci/nodes/<name>`, and pydantic-settings
walks up from there until it finds `.madsci/` (the project root sentinel),
picking up the per-node files in the node dir and the shared files in the
repo root along the way.

### Manager example

To change how often the workcell polls its nodes for status:

```yaml
# settings.yaml
workcell_node_update_interval: 1.5      # was 3.0
```

```bash
docker compose restart workcell_manager
```

To inject a database password without committing it:

```dotenv
# .env  (gitignored)
RESOURCE_DB_PASSWORD=...
DOCUMENT_DB_PASSWORD=...
```

### Node example

To change the USB device path that `sealer_sassy` talks to as a permanent
project default — edit the tracked YAML:

```yaml
# nodes/sealer_sassy/node.settings.yaml
device_path: /dev/ttyUSB2
```

To swap to a different device path for one shift without touching git, create
an override file:

```dotenv
# nodes/sealer_sassy/node.env   (gitignored — create on demand)
NODE_DEVICE_PATH=/dev/ttyUSB99
```

Then:

```bash
docker compose restart sealer_sassy
```

Delete `node.env` (or the offending line) when the override is no longer
needed.

### Env-var form of any YAML key

Every YAML key can also be set as an environment variable by **uppercasing
the key** and prefixing it with the relevant settings prefix. The prefixes:

| Settings class | Prefix        | Example key             | Env var                  |
| -------------- | ------------- | ----------------------- | ------------------------ |
| Lab            | `LAB_`        | `lab_manager_name`      | `LAB_MANAGER_NAME`       |
| Event manager  | `EVENT_`      | `event_database_name`   | `EVENT_DATABASE_NAME`    |
| Experiment     | `EXPERIMENT_` | `experiment_server_url` | `EXPERIMENT_SERVER_URL`  |
| Resource       | `RESOURCE_`   | `resource_server_url`   | `RESOURCE_SERVER_URL`    |
| Data           | `DATA_`       | `data_database_name`    | `DATA_DATABASE_NAME`     |
| Workcell       | `WORKCELL_`   | `workcell_nodes`        | `WORKCELL_NODES` (JSON)  |
| Location       | `LOCATION_`   | `location_server_url`   | `LOCATION_SERVER_URL`    |
| Node           | `NODE_`       | `device_path`            | `NODE_DEVICE_PATH`      |

A few `NodeConfig` fields use explicit aliases to avoid double-prefixing
(`NODE_NAME`, `NODE_ID`, `NODE_TYPE` rather than `NODE_NODE_NAME` etc.). The
YAML key is still the unprefixed field name (`node_name`, `node_id`,
`node_type`).

### `node.env` is gitignored on purpose

`nodes/*/node.env` is gitignored so secrets and host-specific overrides don't
get committed. If you find yourself adding the *same* override every time you
recreate the file, that's a hint it should move into `node.settings.yaml`
instead.

---

## Running the simulated stack

A parallel stack runs the lab with no hardware behind it — useful for developing
experiment applications and workflows off the lab host.

```bash
docker compose -f compose.simulation.yaml up -d --build   # build the node images, bring up the sim lab
docker compose -f compose.simulation.yaml ps
docker compose -f compose.simulation.yaml logs -f sim_ot2_spongebob
```

It is deliberately separate from the real stack at every layer: its own compose
file, its own project name (`rapid446_simulation`), `settings.simulation.yaml`
instead of `settings.yaml`, per-node config under `nodes_sim/` instead of
`nodes/`, and runtime state in `.madsci_sim/`. Simulated nodes listen on the
21xx port range (ot2_spongebob on 2102) so they never collide with the real
ones. Every sim database name ends in `_sim`, and the databases, the cache and
the nodes listen on loopback (127.0.0.1) only.

### Start from a clean state

Before the first run, and whenever you want fresh sim data, remove the old sim
containers together with their volumes:

```bash
docker compose -f compose.simulation.yaml down -v
```

The database containers keep their data in anonymous volumes. Stopped
containers left over from an earlier sim run are reused by the next `up` and
come back with their old databases, so a run you meant to be fresh can start
from stale resources and locations. `down -v` removes the containers and
volumes of the `rapid446_simulation` project only.

### macOS with Rancher Desktop: do not run from `/tmp`

Keep the checkout under your home folder. On macOS `/tmp` is a symlink to
`/private/tmp`, and the Rancher Desktop VM does not see the `/tmp` path. Every
bind mount from a checkout under `/tmp` (the settings files, `nodes_sim/` and
`.madsci_sim/`) then comes up as an empty directory, and nothing reports an
error. The managers start on MADSci's built-in defaults instead of
`settings.simulation.yaml`, and those defaults use the real lab's manager
ports, 8000 to 8006, and several of its database names.

### Simulated nodes are built from your module checkouts

A simulated node runs the same code as the real one and switches behaviour with
`NODE_SIMULATION`. The OT-2 node executes protocols through `opentrons.simulate`,
and `opentrons` is a plain dependency of ot2_module, so any image built from it
can simulate.

`hidex_geraldine` is a different case. The real node reaches Hidex Sense through
a .NET assembly over a named pipe on a Windows host, so no Linux container can
ever run it against hardware. Simulation mode never loads that assembly, which is
the only reason the node runs here at all; its image installs without the
`[hardware]` extra that carries `pythonnet`. `run_assay` returns a synthetic
workbook whose first cell reads `SIMULATED DATA - NOT A MEASUREMENT`.

The node images are **local builds tagged `sim-local`**, not registry images. The
publish workflows of ot2_module and pf400_module are disabled, so the images on
ghcr.io are old builds of main with no simulation mode, and hidex_module publishes
no image. `docker/compose.simulation.yaml` builds them from the module checkouts
beside this repo. For ot2_module and pf400_module these are the same folders the
live `docker/grimm_nodes.compose.yaml` builds from:

```
<parent folder>/
  rapid446_sdl/
  ot2_module/      main (simulation mode since ot2_module #64)
  pf400_module/    add_simulation_to_446_dev (RAPID-446's plate attributes, until they reach main)
  hidex_module/    feature/simulation-mode (simulation mode, until it is merged)
```

```bash
docker compose -f compose.simulation.yaml up -d --build
```

If your checkouts live somewhere else, set their paths in `docker/.env`, which is
gitignored. Paths are relative to `docker/`:

```bash
OT2_MODULE_PATH=../../../modules/ot2_module
PF400_MODULE_PATH=../../../modules/pf400_module
HIDEX_MODULE_PATH=../../../modules/hidex_module
```

Use `docker/.env` rather than the root `.env`. The root `.env` is passed into the
live managers and nodes (`env_file: ../.env`), and Compose reads it for this stack
only when you start the stack with the root `compose.simulation.yaml`, as above.
When it does, its values win over `docker/.env`.

The build takes whatever is checked out in those folders, uncommitted edits
included, so check out the branches above first. On the lab host the ot2_module
and pf400_module checkouts are the ones the live nodes build from, so switching a
branch there for the simulation also changes what the next live build produces.

If the build stops with `additional privileges requested: pass "--allow=fs.read=.."`,
one of the module folders is missing where Compose looks for it. Check the folder,
or its `*_MODULE_PATH` in `docker/.env`. hidex_module has a `Dockerfile` only on
`feature/simulation-mode`.

**Never tag a simulation build `:latest`.** The live
`docker/grimm_nodes.compose.yaml` names `ghcr.io/ad-sdl/ot2_module` and
`ghcr.io/ad-sdl/pf400_module` with no tag, which means `:latest`. A simulation
build tagged that way on the lab host would replace the image the real OT-2s and
PF400 run the next time their containers are recreated. The simulation compose
file fixes the image name at `:sim-local`, so `--build` cannot do that.

The managers are pinned to MADSci v0.8.1 (`ghcr.io/ad-sdl/madsci:v0.8.1` and
`ghcr.io/ad-sdl/madsci_dashboard:v0.8.1`), because the registry's `:latest`
follows MADSci main and changes on every publish.

To test module changes, rebuild the image and recreate the node in one step:

```bash
docker compose -f compose.simulation.yaml up -d --build sim_ot2_spongebob
```

`--build` rebuilds the image from the checkout and recreates the container when
its image changed. `docker restart` is **not** enough: a container stays bound to
the image it was created from, however many times you rebuild.

### `NODE_SIMULATION` outranks the YAML

`NODE_SIMULATION` in the compose file is an environment variable, so it beats
the `simulation:` key in `nodes_sim/<node>/node.settings.yaml`. The two have to
agree, or the node will not do what the YAML appears to say.

---

## Further reading

- [`madsci/CLAUDE.md`](../madsci/CLAUDE.md) — overall MADSci architecture and
  the full configuration precedence rules.
- [`madsci/examples/example_lab/`](../madsci/examples/example_lab/) — the
  canonical reference layout for a v0.8 lab.
- [`MIGRATION_v0.6_to_v0.8.md`](../MIGRATION_v0.6_to_v0.8.md) — the v0.6→v0.8
  migration plan this repo is currently executing.
