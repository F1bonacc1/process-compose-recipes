# Run a Node.js report after its caller exits

A failed job should stop the pipeline before it prints an old result.
This recipe uses three short-lived processes and one local SQLite file.
You can run it again after an interruption. No server stays running.

Use macOS or Linux, Process Compose 1.130.0, Node 24.20+ on 24.x and npm 11.
The example adds three invoice amounts in cents. Keep a sum this small
inline in an app. The point here is to rehearse a restart with synthetic data.

## Set up once

From the repository root, copy the [recipe](process-compose.yaml) into a
new private directory. If you pulled the recipe, start in its `node-worker`
directory and skip the copy. Stop on any error.

```sh
mkdir -m 700 report-app && cp node-worker/process-compose.yaml report-app/ && cd report-app
```

This downloads the pinned first-worker CLI from Primitive Systems. It stops if `invoice-worker`
already exists.

```sh
npx --workspaces=false --ignore-scripts --yes @primitivesystemsdev/first-worker@0.6.0 --init --example &&
cd invoice-worker
```

Review `../process-compose.yaml`, `report.mts` and `first-job/job.json`.
Run only trusted code. It runs with your permissions.

## Run twice

```sh
process-compose --no-server --disable-dotenv -t=false -f ../process-compose.yaml
```

1. `submit-report` saves `demo-1` and exits with a `pending` receipt.
2. `report-worker` runs only that ID. Other pending jobs stay queued.
3. `show-report` prints `{"count":3,"total":250}`. The project exits.

Repeat the command. The first receipt now says `succeeded`. Both the worker
and reader reuse the saved result. To recover a pending request, keep the
directory, code and input bytes intact and run the same command again.

To try a new request, prefix the Process Compose command with
`INVOICE_REQUEST_ID=demo-3`. The three steps share that ID. Use the same
ID and input for a retry. Leave the variable unset for `demo-1`.

Each dependency waits for `process_completed_successfully`. Changing the
input under the same ID fails the first step. With `exit_on_failure`, the
project exits nonzero and skips the reader.
Inspect `node first-job/worker.mjs status demo-1` before retrying.
Use one worker on persistent local disk and a repeatable function. An
interruption before saving a result can cause the calculation to run again.
