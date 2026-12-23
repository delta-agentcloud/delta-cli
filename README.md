# delta-cli

Command-line tool for the Delta Agent Cloud, used to manage Delta Sandbox GPU/CPU compute workloads and invoke Science tools.

## Installation

### Option 1: npx one-click install (recommended)

```bash
npx @delta-agentcloud/cli@latest install
```

This command performs, in order:
1. **Global install** of `@delta-agentcloud/cli` (includes the Go binary)
2. **Select AI tool platforms** (multi-select): generic agent dir `~/.agents/skills/` (Codex/Cursor/OpenCode), Claude Code `~/.claude/skills/`, OpenCode native `~/.config/opencode/skills/`, Cursor `~/.cursor/skills/`, Memento-S dev mode `~/memento_s/skills/`
3. **Install AI Skills** into the selected platforms' skills directories
4. **Initialize config** automatically writing the default server address (no manual base_url entry)
5. **Authenticate** `delta-cli auth login` (interactive; skipped when not a TTY)

AI agents can also install directly with:

> Install delta-cli for me: https://github.com/delta-agentcloud/delta-cli

### Uninstall

```bash
npx @delta-agentcloud/cli@latest uninstall
```

Cleans up the global package, AI Skills from all known platforms, and the config file.

### Upgrade

```bash
# Upgrade CLI + AI Skills
delta-cli upgrade

# Only check whether an update is available (do not upgrade)
delta-cli upgrade --check

# Only upgrade the CLI binary
delta-cli upgrade --cli-only

# Only upgrade AI Skills
delta-cli upgrade --skills-only
```

Upgrading the CLI pulls the latest version via `npm install -g @delta-agentcloud/cli@latest`; upgrading Skills reinstalls AI Skills via `npx skills add`.

On Windows, a native EXE install can be updated with `delta-cli upgrade --cli-only`, which verifies and replaces the EXE from GitHub Releases without Node.js. npm installs update the CLI through npm. Upgrading AI Skills requires Node.js and npm.

### Option 2: Download the binary directly

Download the archive for your platform from [GitHub Releases](https://github.com/delta-agentcloud/delta-cli/releases) (below, `latest` points to the newest version):

```bash
# macOS (Apple Silicon)
curl -L -o delta-cli.tar.gz https://github.com/delta-agentcloud/delta-cli/releases/latest/download/delta-cli-darwin-arm64.tar.gz
tar -xzf delta-cli.tar.gz
sudo mv delta-cli-darwin-arm64 /usr/local/bin/delta-cli
rm delta-cli.tar.gz

# Linux (AMD64)
curl -L -o delta-cli.tar.gz https://github.com/delta-agentcloud/delta-cli/releases/latest/download/delta-cli-linux-amd64.tar.gz
tar -xzf delta-cli.tar.gz
chmod +x delta-cli-linux-amd64
sudo mv delta-cli-linux-amd64 /usr/local/bin/delta-cli
rm delta-cli.tar.gz

# Windows (AMD64, PowerShell)
Invoke-WebRequest -Uri https://github.com/delta-agentcloud/delta-cli/releases/latest/download/delta-cli-windows-amd64.zip -OutFile delta-cli.zip
Expand-Archive -Path delta-cli.zip -DestinationPath . -Force
Move-Item -Path delta-cli-windows-amd64.exe -Destination delta-cli.exe
Remove-Item -Path delta-cli.zip
# Put delta-cli.exe in a directory on your PATH
```

### Option 3: One-line install script (works without npm)

The install script **auto-detects the environment**:
- **npm present** → installs the `@delta-agentcloud/cli` npm package from the official npm registry
- **no npm** → downloads the binary directly (PowerShell + curl on Windows; bash + curl + tar on macOS/Linux, both built in), **no Node.js/npm required**

On Windows it installs the native EXE to `%LOCALAPPDATA%\Programs\delta-cli` and updates the user PATH, with no npm required. After installing, reopen the terminal or IDE and run `delta-cli --version` in PowerShell, CMD, or Git Bash. If an older install still takes precedence, use `where.exe delta-cli` to see the resolved path and adjust the corresponding PATH entry.

On macOS and Linux it prefers npm (using the official npm registry), and downloads the binary directly when npm is unavailable.

```bash
# Linux / macOS
curl -L https://raw.githubusercontent.com/delta-agentcloud/delta-cli/main/install.sh | bash

# Windows (PowerShell)
Invoke-RestMethod -Uri https://raw.githubusercontent.com/delta-agentcloud/delta-cli/main/install.ps1 | Invoke-Expression
```

The script downloads the binary directly from GitHub Releases and verifies the SHA-256. Use the `DELTA_CLI_VERSION` environment variable to pin a version.

### Option 4: npm

```bash
npm install -g @delta-agentcloud/cli
```

> **npm install-script note**: if you see an `allow-scripts` warning during the global install, or the binary is missing afterward, do either:
>
> 1. Approve this package's install script for this global install only:
>
>    ```bash
>    npm install -g @delta-agentcloud/cli --allow-scripts=@delta-agentcloud/cli
>    ```
>
> 2. Run `delta-cli` once — the first invocation installs the binary automatically.

`postinstall` downloads the binary for the current platform:

1. The mirror specified by the `DELTA_CLI_MIRROR` environment variable (if set; must be HTTPS and allow the full-prefix format, e.g. `https://your-mirror`)
2. The GitHub source `https://github.com/delta-agentcloud/delta-cli/releases/download/...` (fallback)

If the download fails during install:

- Run `delta-cli` once; it will automatically retry the download.
- Or set a local archive path before installing:

```bash
DELTA_CLI_ARCHIVE=/path/to/delta-cli-linux-amd64.tar.gz npm install -g @delta-agentcloud/cli
```

Common environment variables:

| Variable | Description |
|----------|-------------|
| `DELTA_CLI_MIRROR` | Download mirror root, e.g. `https://your-mirror`. The script expands it to the full-prefix format (`<mirror>/https://github.com/...`). Must be HTTPS and allowlisted. |
| `DELTA_CLI_MIRROR_ALLOWLIST` | Additional allowed hosts, comma-separated. |
| `DELTA_CLI_ARCHIVE` | Path to a pre-downloaded `.tar.gz` / `.zip` to skip the network download. |

## Quick Start

### 1. Initialize configuration

```bash
delta-cli config init
```

The default gateway is `https://delta-infra-nacos.laddery.uk`, and an existing config keeps its original address. Interactive init prompts for an API Key if it is not provided; it can be skipped and configured later with `auth login`.

For a self-hosted deployment, provide the gateway root address. The CLI appends `/sandbox/api/v1`, `/science_tool` or `/infra`; do not repeat the API path.

```bash
# Via flag
delta-cli config init \
  --base-url https://your-gateway.example.com \
  --apikey your-api-key

# Via environment variable
export DELTA_INFRA_BASE_URL=https://your-gateway.example.com
export DELTA_INFRA_API_KEY=your-api-key
delta-cli config init
```

The config file is stored at `~/.delta-infra/config.json` (mode 0600).

### 2. Authentication

Only **API Key** authentication is supported (Bearer Token authentication has been removed).

**Get an API Key**: sign in to the Delta Agent Cloud **web console** and generate a key on the **API Keys** page.

```bash
# Log in
delta-cli auth login --apikey <your-api-key>

# Interactive login (paste the API Key directly)
delta-cli auth login

# Show the auth method in effect locally
delta-cli auth status
```

`auth status` only inspects local config. Use `delta-cli quota` to read-only verify whether the current gateway and credential can reach the quota endpoint.

You can also provide credentials via the environment variable `DELTA_INFRA_API_KEY=<key>`.

`DELTA_INFRA_API_KEY` overrides `apikey` in the config file. `config init` persists the values you provide; omitting the credential for the same server may keep the old value, while changing the server clears the old server's credential. `auth login` refuses to write when a temporary base URL differs from the stored one. API keys stored in the legacy `token` field are migrated to `apikey` automatically; JWT token authentication is no longer supported, and JWTs in the config are dropped on load — run `delta-cli auth login --apikey <key>` to reconfigure.

### 3. Sandbox lifecycle

For pure CPU tasks, first filter images with `delta-cli sandbox images --cpu-only`, then pass the returned `image_name` to `create --image-name` and set `--gpu 0`. `--cpu-only` is a listing filter; `--gpu 0` is what specifies the number of cards requested at create time. For zero-card tasks, omit `--gpu-type` and `--gpu-mem`.

```bash
delta-cli sandbox images --cpu-only
delta-cli sandbox recommend --cpu 2 --memory 8Gi --gpu 0
```

For a zero-card request the new server recommends only images that are visible, support pure CPU, and meet the minimum CPU and memory requirements; when nothing matches, the new CLI exits 7 with `error.details.error_code` set to `NO_IMAGE_FOUND`. An older server may recommend GPU-only images, so check the catalog. An older CLI may show only the error message and hint. The following is a GPU task example.

### Private images (image snapshots)

You can save a configured sandbox's root disk as your own immutable private image version, then create new independent sandboxes from it:

```bash
# 1. Create a source sandbox (initially requires the shared workspace to be disabled)
delta-cli sandbox create --image-name "PyTorch CUDA13 (GPU)" --cpu 2 --memory 8Gi --gpu 1 --shared-workspace=false --max-life 120

# 2. Save it as a private image and wait for ready (saving again under the same name creates a new version)
delta-cli sandbox image save "$SID" --name torch-dev --description "PyTorch 2.4 + CUDA 12.4" --wait --timeout 900

# 3. View your own private images
delta-cli sandbox image list
delta-cli sandbox image get "$PRIVATE_IMAGE_ID"

# 4. Create a new sandbox from that version (each create is an independent instance with freshly allocated resources and lifecycle)
delta-cli sandbox create --private-image-id "$PRIVATE_IMAGE_ID" --cpu 2 --memory 8Gi --gpu 1 --shared-workspace=false

# 5. Delete the version when no active sandbox uses it
delta-cli sandbox image delete "$PRIVATE_IMAGE_ID"
```

Notes:
- `--private-image-id` is mutually exclusive with `--image-name`/`--image`; `private_image_id` is immutable and the name is only for human identification — scripts should store the ID.
- Only supported private-compute source sandbox root disk filesystems are saved; processes/memory/GPU memory/connections are not saved. The source sandbox must use `--shared-workspace=false` and pass the isolation check.
- Only versions in `ready` state can be used to create sandboxes; versions that are saving or preparing cannot be deleted (`PRIVATE_IMAGE_BUSY`).
- Release sandboxes using the version before deleting it, otherwise the delete returns `PRIVATE_IMAGE_IN_USE`.
- Private images are disabled by default (all tiers have `allow_private_images=false`). Administrators can authorize per user (`PUT /api/admin/private-images/users/{user_id}/permission`) or enable `allow_private_images` per tier; user-level authorization takes precedence over tier settings, and an admin role only means unlimited resources — access is still denied by default.
- Private image quotas (version count, per-version/account total, concurrent saves, tier resource configuration) are server-limited; view them through the `private_images` field of `delta-cli quota` (`allowed` indicates whether the current account is authorized; when `unlimited=true`, limit fields are `null`).
- `save` without `--wait` only means the request was accepted (usually returns `creating`) and does not mean the save ultimately succeeded; poll with `sandbox image get` until `ready` or `failed`.
- `save --wait` waits for the final state: `ready` succeeds; `failed`/`deleted` return an error; `failed_cleanup` keeps polling until `--timeout` (after a timeout, confirm with `image get`; background cleanup may still be running).
- Error codes distinguish: `PRIVATE_IMAGE_DISABLED` means the private image feature is globally disabled; `PRIVATE_IMAGES_DISABLED` means the current account has no permission (default deny, user forbidden, or tier not enabled).
- External responses only expose user-facing fields such as `private_image_id`, never internal snapshot IDs, repository references, or digests.

```bash
# Create a sandbox with a GPU (--max-life defaults to 30 minutes; raise it for long tasks)
# ⚠️ Lifecycle timing (see skills/delta-sandbox/references/lifecycle.md):
#   - Private compute: the clock starts when the create request is accepted, and the
#     image pull / readiness time counts towards max-life; the platform reclaims the sandbox at expiry.
#   - Third-party compute: the clock starts when the sandbox is ready (started_at),
#     and the server-side cleanup reclaims it at max-life plus up to 10 minutes of grace.
#   - Auto-reclaim does NOT write back to OSS. Pull important files ahead of time and verify them.
#     `sandbox status` returns expires_at / reclaim_source /
#     termination_reason, and a finished sandbox stays queryable.
# ⚠️ Resource semantics: `--memory` is the container CPU memory TOTAL (one per sandbox); `--gpu-mem` is the memory PER CARD (MiB) —
# `--gpu 2 --gpu-mem 8000` = 8000MiB per card, 16000MiB total (private compute schedules straight from the per-card annotation;
# third-party compute backends treat --gpu-mem as total memory ÷ card count). The per-card memory limit is visible via `sandbox resources` (the private-compute group's `memory_mib`).
# Note: the server removed the shmSize / devices resource fields; the CLI's --shm-size / --devices have been removed.
# `--ready-timeout` caps how long the CREATE step waits for the sandbox to become ready (seconds, default 600, range 10-1800):
# a cold node fetching a large image layer (e.g. 2.9GB) often takes longer than 60s, so raising it avoids error_code=SandboxReadyTimeout.
# Applies to all compute sources (private compute / third-party compute). Distinct from --max-life (the lifetime, clock origin as above).
delta-cli sandbox create \
  --image-name "PyTorch CUDA13 (GPU)" \
  --cpu 4 --memory 16Gi --gpu 1 \
  --max-life 120

# To disable auto-cleanup, use --no-auto-cleanup at create time and destroy explicitly after the task.

# Run a command (short tasks run synchronously; use run-bg instead of run for long tasks)
delta-cli sandbox run <sandbox_id> \
  --command "<command>" \
  --timeout 3600

# sandbox run outputs SSE by default. On success stdout carries raw data: frames; on failure an error envelope may be appended;
# exit_code / log_file / stdout_tail / duration_seconds are in the complete frame
delta-cli sandbox run <sandbox_id> --command "echo '{\"status\":\"ok\",\"result\":\"done\"}'" --timeout 60

# Automation/orchestration: --format json (same as --json-result) prints exactly ONE JSON envelope,
# whose data holds execution_id / finished / exit_code / stdout_tail / stderr_tail /
# stdout_size / stderr_size / log_file / duration_seconds / result_summary.
# The field names match the complete frame; on failure it is still a single object:
# {"ok":false,"error":{...},"data":{...}} and the process exits non-zero.
delta-cli sandbox run <sandbox_id> --command "python run.py" --timeout 600 --format json

# Background task + wait + unified result
delta-cli sandbox run-bg <sandbox_id> --command "python train.py" --timeout 3600 --wait --format json

# If the task wrote result.json in the sandbox working directory, read and download it
delta-cli sandbox read <sandbox_id> --path result.json
delta-cli sandbox pull <sandbox_id> --source result.json --target ./result.json

# Verify the results and local files, then destroy. If you only get `pending`, query the final state with the returned request_id
delta-cli sandbox kill <sandbox_id>
delta-cli sandbox operation <request_id>
```

- Before the first submission, **save a unique idempotency key** `--idempotency-key` and the parameters for each logical request. On a disconnect, `pending` or `uncertain`, first reconcile with `sandbox operation <request_id>`. When the request ID is missing, look it up by idempotency key with `sandbox operation --operation create --limit 20`. When retrying the same request, reuse the original key and parameters. On `IdempotencyConflict`, check the parameters; do not treat the conflicting record as this result. After a successful replay, confirm the sandbox is still usable with `sandbox status <sandbox_id>`.
- Automation scripts should **check both the process exit code and the execution result**, verifying `ok`, `finished`, `exit_code` and the execution ID. `result_summary` may carry only progress information, so validate the business result independently. The CLI does not generate `result.json` automatically.
- **A directory download may still return `ok=true` when files are missing.** Verify `warnings`, `incomplete`, `files`, `entries`, the local files and `digest_verified`. When a filter matches nothing there may be no `incomplete`. Restore the required files before running `kill` or `finish`.
- **Check destroy and write-back separately.** `operation_status=pending` only means accepted. Query `data.status` with `sandbox operation <request_id>`. A successful destroy may still fail to write back. Write-back is confirmed only when `data.writeback_status` in the direct receipt, or `data.result.writeback_status` in the ledger, is `succeeded`; `failed` means failure, `skipped` means skipped, and a missing field means the outcome is unknown.

## Command list

### Global commands

| Command | Description |
|---------|-------------|
| `delta-cli config init` | Initialize the config file |
| `delta-cli config show` | Show current config (sensitive fields masked) |
| `delta-cli config set <key> <value>` | Set a config value |
| `delta-cli config remove <key>` | Remove a config value (supports `apikey`) |
| `delta-cli auth login` | Interactive login (enter an API Key) |
| `delta-cli auth login --apikey <key>` | API Key authentication |
| `delta-cli auth status` | Show the auth method in effect locally; does not contact the server |
| `delta-cli upgrade` | Upgrade the CLI and AI Skills to the latest version |
| `delta-cli upgrade --check` | Check whether an update is available |
| `delta-cli upgrade --cli-only` | Only upgrade the CLI binary |
| `delta-cli upgrade --skills-only` | Only upgrade AI Skills |
| `delta-cli usage` | Show current user info and remaining credits (credits only, not hardware quota) |
| `delta-cli quota` | Show account hardware quota: GPU/GPU memory/CPU/memory/concurrency limits, used and remaining, GPU trial duration, and GPU/provider/model/image allowlists (`null` = unlimited, `0` = zero quota). Also includes the `private_images` private image quota: version count/concurrent saves, per-version limit, account total, used/reserved, the `allowed` permission switch, and `unlimited` (when `true`, limit fields are `null`) |
| `delta-cli quota --pool` | Parent account: show the sub-account hardware quota pool (pool, allocated, remaining to allocate); a sub-account receives its inherited effective values |
| `delta-cli --version` | Show version |

### Sandbox commands

> **Tip**: `sandbox list` (list sandbox instances) differs from `sandbox ls <id>` (list a directory); don't confuse them.

> **Paths inside the sandbox**: a path that points *inside* the sandbox (`--path`, the remote part of `write-multiple --entry`, `upload --target`, `pull --source`, `run`/`run-bg --log-file`) is prefixed with the sandbox working directory when it is relative, and absolute paths are used as-is; paths that point at the *local* machine (`write --source`, `upload --source`, `pull --target`, `read --output`) are local and are never rewritten.

| Command | Description |
|---------|-------------|
| `delta-cli sandbox list` | List the current user's sandbox instances (the new server returns summary fields `sandbox_id`/`status`/`image` by default; use `sandbox status <id>` when you need the full fields) |
| `delta-cli sandbox resources` | Show the platform's live inventory (GPU/memory/cores) grouped by compute source (`compute_sources[].source`: private / third-party); this is platform inventory, not account quota — use `delta-cli quota` for account limits |
| `delta-cli sandbox images [--cpu-only]` | With `--cpu-only`, list only images with `supports_cpu_only=true`. Omit the filter to see the available image list (each entry has `image_name`/`tags`/`description`/`supports_shared_workspace`; the new server may also include `source` (always present; private/third_party)/`provider_label`/`compatible_gpu_types` — the last one can be used to pick a `--gpu-type` allowed by your plan. `supports_shared_workspace=true` means that compute source supports a shared workspace and can pair with `--shared-workspace`; the actual seed/write-back is decided at create time by probing for rclone inside the image) |
| `delta-cli sandbox image save <sid> --name <name> [--description <description>] [--idempotency-key <key>] [--wait] [--timeout <sec>]` | Save a running source sandbox's root disk as an immutable private image version; **the source sandbox requires `--shared-workspace=false`**. Saving again under the same name creates a new version. Without `--wait` it only reports acceptance (usually `creating`), so poll `image get` for the final state; `--wait` waits for `ready`, returns an error for `failed`/`deleted`, and keeps polling on `failed_cleanup` until timeout. `--idempotency-key` reuses the same save on retry. Returns `private_image_id`, `name`, `version`, `status`, etc. |
| `delta-cli sandbox image list` | List the current user's own private images (including `description`, `version`, `status`, `size_bytes` and a `quota` summary; excludes deleted versions; only returns your own versions) |
| `delta-cli sandbox image get <private_image_id>` | Show private image details/status (`pending`/`creating`/`verifying`/`ready`/`failed`/`failed_cleanup`/`deleting`/`deleted`); `failed` carries `error_code`/`error_message`, and `failed_cleanup` means the save failed while background resource cleanup is still retrying |
| `delta-cli sandbox image delete <private_image_id>` | Delete a private image version; returns `PRIVATE_IMAGE_IN_USE` when used by an active sandbox and `PRIVATE_IMAGE_BUSY` while saving; on success cleans up snapshots and image registry artifacts and returns the quota |
| `delta-cli sandbox recommend --cpu N --memory XGi [--gpu N] [--gpu-mem N]` | The recommendation may include `source`, `gpu_type` and `provider_label`. `estimated_price_per_hour` may be null; when a credit quote is present, read `credits` and `price_unit` together. |
| `delta-cli sandbox create [--image-name <image name> \| --private-image-id <private image ID>] [--cpu N --memory XGi --gpu N] [--gpu-type <model>] [--gpu-mem N] [--max-life M] [--idempotency-key <key>] [--ready-timeout S] [--no-auto-cleanup] [--shared-workspace=true\|false]` | Create a sandbox container; `--gpu` defaults to 0 (`--image` is the legacy alias; **`--idempotency-key`**: retrying with the same key replays the original sandbox instead of creating a second one, and a different request under the same key is rejected; the response carries `request_id`/`operation_status`/`replayed`; `--no-auto-cleanup` disables both the platform TTL and the server-side cleanup, so only an explicit kill/finish destroys it; `--shared-workspace` defaults to true: enables the shared workspace (seed/write-back determined at create time by probing for rclone in the image; skipped when absent, data not persistent across sandboxes); false skips seed/write-back, suited to fast tasks; `--ready-timeout` applies to all compute sources (default 600, range 10-1800) — raise it on a cold node fetching a large image for the first time to avoid `error_code=SandboxReadyTimeout`, and note it is unrelated to `--max-life` (lifetime); `--shm-size` / `--devices` were removed together with the server's shmSize/devices fields; `--private-image-id` creates a new instance from an immutable private image version, is mutually exclusive with `--image-name`/`--image`, uses a dedicated endpoint, and reports an explicit error on an older server that does not support it rather than falling back to a default image) |
| `delta-cli sandbox extend <id> --max-life N` | **Dynamically extend** a running sandbox's max-life (N must exceed the elapsed lifetime and be ≤10080; the new expiry must be later than the current expiry — **extend-only, shortening is not accepted**; use `kill`/`finish` for an early reclaim; `--no-auto-cleanup` sandboxes need no renewal); without `--max-life` it queries the current lifecycle (elapsed/remaining/expiry); `status` output includes a `data.lifecycle` summary (elapsed/remaining/expiry; omitted when the lifecycle API is unavailable) |
| `delta-cli sandbox connect <id>` | Connect to a sandbox |
| `delta-cli sandbox status <id>` | Show sandbox status; returns `expires_at` / `reclaim_source`, and a finished sandbox stays queryable with `termination_reason` / `termination_remark` / `terminated_at` (e.g. `max_life_exceeded` / `platform_expired` (platform-side expiry) / `platform_failed` (Pod failure) / `platform_terminated` (other remote termination) / `platform_gone` (the remote object no longer exists) / `user_killed` / `user_finished`; the underlying k8s reason is in `termination_remark`) |
| `delta-cli sandbox finish <id> [--results <JSON object>] [--no-wait]` | Submit structured results and destroy. To keep files, download and verify them first. `--no-wait` only waits for acceptance. |
| `delta-cli sandbox kill <id> [--no-wait]` | Destroy a sandbox. As with `finish`, shared-workspace write-back depends on the image and the backend and must be verified separately. |
| `delta-cli sandbox operation [request_id] [--sandbox-id <id>] [--operation create\|destroy] [--limit N]` | Query the server-side operation ledger: with a `request_id` it fetches that single operation, otherwise it lists the recent create/destroy records (terminal state, time, reason) for billing and resource reconciliation; failed records carry a `diagnostics` summary (`error_code`/`stage`/`hint`/`provider_label`), so the nested `result` does not need to be parsed |
| `delta-cli sandbox run <id> --command "..." [--timeout <sec>] [--format sse\|json] [--json-result] [--summary/--no-summary] [--artifacts]` | Run synchronously; passes SSE through by default. `--format json` or `--json-result` prints one JSON envelope. The CLI exits 8 when a non-zero command exit is confirmed, and exits 13 when the execution result cannot be confirmed. `--summary` and `--artifacts` only apply on the legacy-server fallback path. |
| `delta-cli sandbox run-bg <id> --command "..." [--timeout <sec>] [--wait] [--cancel-on-timeout] [--format sse\|json] [--json-result] [--summary/--no-summary] [--artifacts]` | Run a command in the background; without `--wait` it returns `{execution_id, sandbox_id}` immediately (with `--format json`, the unified result object with `finished=false`); with `--wait` it follows via SSE (raw `data:` frames to stdout, no trailing envelope); `--format json` prints exactly one envelope with the same structure as `sandbox run --format json`. **On a wait timeout** → `error.type=timeout` and a **non-zero** process exit code, with `error.details` keeping `sandbox_id`/`execution_id`/`remote_state` (`not_cancelled`/`cancelled`/`cancel_failed`) so the command can be queried or cancelled afterwards; `remote_state=not_cancelled` means only the local wait stopped and **the remote command may still be running**. The remote command is left running by default — add `--cancel-on-timeout` to cancel it (a failed cancel is reported as `cancel_failed`) |
| `delta-cli sandbox logs <id> [--execution-id <eid>] [--tail N --grep <pattern> --context N] [--stream]` | Show background logs (`--execution-id` may be omitted: the query is then sandbox-scoped and the server uses Elasticsearch, returning an array grouped by execution_id); by default it returns `stdout_tail` (~800 bytes) + `stderr_tail` (~200 bytes) + `stdout_size`/`stderr_size`; `--tail/--grep/--context` filter both streams; `--stream` follows live (SSE) |
| `delta-cli sandbox cancel <id> --execution-id <eid>` | Interrupt a background command |
| `delta-cli sandbox read <id> --path <path> [--output <local path>] [--tail N] [--grep <pattern>] [--offset N] [--limit N] [--context N] [--max-bytes N] [--parse-json]` | Direct reads return `content` or `content_base64`. When filtering is combined, `--tail` selects the trailing lines first, then `--grep` and `--context` narrow them, and finally `--offset` bytes are skipped from the filtered result. When both `--limit` and `--max-bytes` are positive, the smaller wins. Non-UTF-8 bytes, and ranges that cut through a multibyte character, use Base64. After filtering, `size` and `sha1` reflect the bytes actually returned. An older CLI may still return the full Base64 and the original file digest. `--output` writes the selected content locally, and an older server that returns only lossy text reports `byte_exact=false`. A full file via `--output` uses the chunked download; verify `digest_verified`. When the target is an existing directory, the file keeps its own name. |
| `delta-cli sandbox pull <id> --source <sandbox path> --target <local path> [--pattern <glob>] [--concurrency N] [--no-resume] [--no-verify]` | Pull files/dirs from the sandbox to local (mirror of `upload`; flag direction reversed: source=remote, target=local). **Directories are always pulled recursively** (`--recursive` is kept for compatibility only and is no longer needed); the transfer uses the **chunked download** path: binary-safe, end-to-end **sha256** verified (`digest_verified`), **resumable** (a partial `<target>.delta.part` is reused), and **parallel** across files and chunks (`--concurrency`, default 4) — so a large file is not bound by a single command timeout. The server publishes its limits with every response (`limits`): 4 MiB chunks (16 MiB max), 100 GiB max per file, 120 s per chunk, 600 s for the whole-file digest. `--no-resume` ignores a leftover `.delta.part`; `--no-verify` skips the sandbox-side sha256 comparison. **The payload moves as raw bytes** (the server's binary endpoint, so it is not inflated by base64; older servers fall back automatically), and **the chunks must tile the whole file**: a missing or interrupted chunk of a single file is an error. A directory download additionally requires checking each receipt and the local files. When `--target` names an existing local directory, the file is written inside it under its own name (the way `cp file dir/` works) |
| `delta-cli sandbox write <id> --path <path> --source <local path>` | Write a file. **Binary-safe**: the content travels as raw bytes (the server's binary endpoint, with a base64 fallback for older servers) and the CLI declares its `size`/`sha256`, which the server verifies before writing (a mismatch is rejected); the response carries `server_sha256`/`sha256`/`size`/`size_verified`. A `--source` above 32 MiB goes through the streaming upload path instead of being read into memory |
| `delta-cli sandbox write-multiple <id> --entry <remote path>=<local path>` | Write multiple files; on partial failure it returns a non-zero exit code and keeps a per-item receipt |
| `delta-cli sandbox ls <id> --path <path>` | List a directory (a path that is a file, or is missing, is rejected with an explicit error instead of a generic provider failure) |
| `delta-cli sandbox stat <id> --path <path>` | File metadata |
| `delta-cli sandbox mv <id> --entry <src=dest>` | Move/rename. On partial failure, `entries` holds the completed items, `errors` the failed or unconfirmed ones, and `not_attempted` the skipped ones (if any). Verify unconfirmed items before retrying |
| `delta-cli sandbox replace <id> --path <path> --old <text> --new <text>` | Replace by literal string, case-sensitive |
| `delta-cli sandbox chmod <id> --path <path> --mode <octal>` | Change permissions |
| `delta-cli sandbox rm <id> --path <path>` | Delete a file. **Files only**: a directory path is rejected (use `rmdir`), and a path that does not exist is an error rather than a silent success |
| `delta-cli sandbox rmdir <id> --path <dir>` | Recursively delete a directory (cannot be undone). **Directories only**: a file path is rejected and the file is left untouched, and a path that does not exist is an error |
| `delta-cli sandbox mkdir <id> --path <dir>` | Create a directory |
| `delta-cli sandbox search <id> --path <root> --pattern <glob>` | Search files (an unterminated glob such as `[` is rejected instead of silently matching nothing) |
| `delta-cli sandbox working-directory <id>` | Get the sandbox working directory path |
| `delta-cli sandbox upload <id> --source <local dir> --target <sandbox path>` | Upload a directory (tar.gz + auto-extract); exits 12 when the remote manifest is missing files or sizes disagree |
| `delta-cli sandbox expose <id> [--port N]` | Expose a sandbox service port to the public internet (frp tunnel), default port 8700 |
| `delta-cli sandbox exposes <id>` | List the sandbox's active public port tunnels; `data.sandbox_exists=false` means the sandbox is no longer running (the list is empty) - stop polling and create a new sandbox |
| `delta-cli sandbox dispose <id> --port N` | Recycle a public port tunnel (specify the port). Disposing on an already-destroyed sandbox is an idempotent success (`data.already_gone:true` + `data.error_code:"sandbox_already_gone"`, not a failure); when that port has no active tunnel it returns `data.error_code:"expose_not_found"` |

### Science tools

> The Science Server is derived from `base_url` (`{base_url}/science_tool`); no separate `science_base_url` config is needed.
> The Sandbox API is likewise derived from `base_url` (`{base_url}/sandbox/api/v1`).

| Command | Description |
|---------|-------------|
| `delta-cli science list` | List all enabled science tools |
| `delta-cli science get <tool_name>` | Show details for a tool |
| `delta-cli science invoke --tool <tool_name> --endpoint <endpoint_name> [--data '{"key":"value"}'] [--params '{"key":"value"}']` | Invoke a tool endpoint |
| `delta-cli science endpoints list <tool_name>` | List all endpoints of a tool |
| `delta-cli science task submit --tool <tool> --operation <operation> --input '<json>' [--wait]` | Submit a durable Science task |
| `delta-cli science task get/list/cancel/invocations/artifacts` | Query, cancel tasks, and read invocation/artifact metadata |
| `delta-cli science file invoke --tool <tool> --endpoint <operation> --file <path>` | Invoke a controlled file/multipart operation |
| `delta-cli science file download --tool <tool> --endpoint <operation> --params '<json>' --output <path>` | Download a file and compute its SHA-256. When there is no attachment header and the JSON file matches the legacy success envelope (e.g. `{"code":0,"data":...}`), use `--raw-json` to keep the full content. Business errors still exit non-zero |

`tools.name` and `tool_endpoints.name` are the only authoritative names for Science tool calls.
`science list` and `science endpoints list` show the enabled entries from the server database verbatim;
`science invoke` passes `--tool` and `--endpoint` verbatim, with no alias mapping or legacy-name compatibility.

Since v1.1.1 the online catalog includes `qe` (Quantum ESPRESSO DFT, 20 endpoints: task
submit/query/logs/artifact/PP library, etc.) and `materials-design` (durable materials agent
modeling, 7 endpoints: health/capabilities/job-submit(multipart)/job-status/job-cancel, etc.).
See the Skill docs `skills/delta-science/references/qe.md` and
`skills/delta-science/references/materials-design.md`.
The cloud XRD phase-identification, artifact, CIF simulation and refinement contract is in
`skills/delta-science/references/xrd.md`.

## Output format

Most commands return a single JSON envelope. `sandbox run`, `sandbox run-bg --wait` and `sandbox logs --stream` output an SSE/event stream by default. A stream may append an error envelope after events, and a wait timeout may first print an `ok=true` snapshot. Read until the process exits before judging the result. Use `--format json` when running commands from automation.

```json
{"ok":true,"data":{"sandbox_id":"sb-xxx","status":"running"}}
```

```json
{"ok":false,"error":{"type":"auth","message":"not authenticated","hint":"run 'delta-cli auth login'","request_id":"create_a1b2c3"}}
```

`error.hint` gives the actionable next step (for a failed create it names the concrete cause - for example, the image was not cached on the target node, so retry or pick a GPU type whose node already has the image), and `error.request_id` identifies the same failure in the server log. On the new server, a failed create also carries structured diagnostics in `error.details` (`diagnostics_version`/`stage`/`retryable`/`suggested_actions`, plus nested `details` such as `suggested_gpu_types` and `provider_label`); when the client has no hint table for an error code, it prefers the server-provided `hint`.

Judge the result first from `error.type` and the process exit code. A business error code may appear in `error.details.error_code`, and a receipt such as an idempotent success may carry `data.error_code`. On error, `data` may still be returned for recovery. Avoid depending on the `message` text.

Error types and exit codes:

| Type | Exit Code | Scenario |
|------|-----------|----------|
| validation | 2 | Argument error — includes a file path used where a directory is required (or the reverse) and an invalid glob |
| auth | 3 | Not authenticated |
| permission | 4 | Insufficient permission |
| not_found | 5 | Resource does not exist |
| network | 6 | Network error |
| api | 7 | Server error |
| command_failed | 8 | Command inside the sandbox exited non-zero |
| internal | 10 | Client internal error |
| timeout | 11 | `run-bg --wait` local wait deadline elapsed (the remote command may still be running; see `error.details`) |
| content_integrity_mismatch / content_size_mismatch | 12 | File-transfer verification failed (sha256 or byte-count mismatch) |
| unknown_execution_state | 13 | The execution result cannot be confirmed and the command may still be running. Keep the execution ID and verify with `sandbox logs <id> --execution-id <eid>` |

## AI Agent Skills

delta-cli ships built-in AI Agent operation manuals (Skills) that help assistants such as Claude Code use the CLI correctly:

```bash
# Install all Skills from the repo
npx skills add delta-agentcloud/delta-cli -y -g

# Install only the unified Science Skill
npx skills add delta-agentcloud/delta-cli -s delta-science
```

Skill files live under `skills/`:
- `delta-shared/` — shared global rules (auth, config, error handling)
- `delta-sandbox/` — Sandbox operation guide (lifecycle, command routing)
- `delta-science/` — the single Science entry point, with the unified Delta CLI wrapper, cross-tool workflows, and
  on-demand references for PubChem, RDKit, pymatgen, XRD, GSAS-II, QE, LAMMPS, Delta-BO, LDM-BO, SynBO,
  AntBO, materials-design, strbo and protein/bioinformatics (`protein_tools`); the protein
  endpoint contracts live under `skills/delta-science/references/protein/`

Hosts such as Memento only need to select `delta-science`. The Skill selects the tool and
operation from a natural-language research goal and loads only the reference for the current
tool, avoiding the planner overhead of many independent Skills. Upgrades automatically remove
the old standalone Science Skills.

### Adding a Science tool or operation

The tool catalog is maintained by the Science Server database. To add a tool, configure a
`tools` record and its `tool_endpoints` records; set `status=false` to disable. The CLI needs
no static table sync or new commands. To let an AI auto-select a new tool and safely assemble
requests, also update the tool-selection table in `skills/delta-science/SKILL.md` and the
corresponding `skills/delta-science/references/<tool>.md`; the references directory holds only
real tool docs, never meta-docs such as catalogs, routing, service maps or cross-tool
workflows. The canonical tool name in the database must exactly match the tool table and its
reference.

## Development

```bash
# Local build
make build

# Run tests
make test

# Lint
make lint

# Cross-platform build (produces platform binaries in bin/)
make release

# Install into the system PATH from source (default /usr/local/bin; macOS / Linux)
make install

# Custom install prefix
make PREFIX=$HOME/.local install

# Windows source install (pick one)
# A: install to GOPATH/bin with go install, from the repository root
go install ./cmd/delta-cli

# B: run the PowerShell script from the repo root to build and add to the user PATH
# .\install-from-source.ps1
# .\install-from-source.ps1 -InstallDir "$env:USERPROFILE\bin"
```

### Daily development flow

After modifying `skills/` or building `delta-cli`, sync to the Memento-S project for it to take effect:

```bash
# 1. Sync the full Skill set via the install wizard
node scripts/install-wizard.js

# 2. Build the Windows version with Docker (when no local Go toolchain is available)
docker run --rm -v "$(pwd):/src" -w /src \
  -e GOPROXY=https://proxy.golang.org,direct \
  golang:1.23 \
  sh -c 'go build -buildvcs=false \
    -ldflags "-X github.com/delta-infra/delta-infra-cli/internal/build.Version=$(git describe --tags --always --dirty 2>/dev/null || echo dev)" \
    -o bin/delta-cli-windows-amd64.exe ./cmd/delta-cli'

# 3. Place delta-cli into Memento-S's node_modules/.bin (replacing the old version)
cp bin/delta-cli-windows-amd64.exe \
   <memento-s>/electron_rebuild/node_modules/.bin/delta-cli

# 4. Restart the Memento-S sidecar to pick up the new binary
#   Reload in the Electron UI, or restart the sidecar process manually
```

> **Note**: after replacing `delta-cli`, if `apikey` is already configured in `~/.delta-infra/config.json` (an API Key stored in the legacy `token` field is migrated automatically),
> the Sandbox and Science Skills work immediately; otherwise configure it first with `auth login --apikey`.

## Build and Release

### Local build

```bash
# Local build
make build

# Run tests
make test

# Lint
make lint

# Cross-platform build (produces platform binaries in bin/)
make release
```

> `make release` only produces platform binaries (e.g. `bin/delta-cli-linux-amd64`); it does not package them. Use `release.sh` for packaging and publishing.

### One-click release (maintainers)

The `release.sh` script at the repo root drives the full release flow:

```bash
export GH_TOKEN=<your-github-pat>
export NPM_TOKEN=<your-npm-token>
./release.sh <version>
```

Script steps:
1. Update the `package.json` version and cross-compile the 5 platform binaries (prefers Docker + `make release`, falls back to the local Go toolchain when Docker is unavailable).
2. Produce `.tar.gz` / `.zip` archives and SHA-256 checksums in `bin/`, and update the root `checksums.txt`.
3. Run the public-sync planner tests (`.ci/sync-public-github.test.js`).
4. Commit the source commit and create the tag (`chore: release vX.Y.Z`), then push the GitLab `main` branch and the tag (`PUSH_SOURCE` defaults to 1 — any other value aborts; the public sync depends on this step).
5. Sync the allowlisted public file tree and the tag to the public repo `delta-agentcloud/delta-cli`.
6. Create the GitHub Release and upload the binary archives and checksums via `.ci/publish-github-release.js`.
7. Run `npm publish --access public` to publish `@delta-agentcloud/cli`.

`gh` CLI and Node.js/npm must be installed, and `GH_TOKEN` and `NPM_TOKEN` configured. See `.gitlab-ci.yml` for the CI flow.

## In-sandbox mirror auto-configuration

At sandbox creation, the server **auto-detects the deployment's network region** (mainland China / overseas) and, when the region is mainland China, injects mirror configuration into the container. No manual configuration is needed — it works on entry.

- **Mainland China (domestic)**: the server injects mirror config so `pip install` / `npm install` / `git clone` / HuggingFace downloads use domestic mirrors.
- **Overseas**: no mirrors are injected; each package manager uses its official source.
- The server probes connectivity to `pypi.org` / `npmjs.org` to decide the region (cached; falls back to overseas on probe failure, i.e. fail-open).

Four categories of configuration are covered:

| Type | Description | Example |
|------|-------------|---------|
| pip index-url | Python package index | `https://pypi.tuna.tsinghua.edu.cn/simple` |
| npm registry | Node package source | `https://registry.npmmirror.com` |
| HF_ENDPOINT | HuggingFace download domain | `https://hf-mirror.com` |
| git insteadOf | GitHub clone proxy | `https://gh-proxy.com/https://github.com` |

Third-party compute (overseas platform) has mirror injection off by default; it takes effect only when operations explicitly enable it.

> **Note the two separate mirror mechanisms**: this in-sandbox mirror config targets the **package managers inside the sandbox** (pip / npm / git / HF). It is unrelated to the CLI's own download mirror `DELTA_CLI_MIRROR` — `DELTA_CLI_MIRROR` is used only to **install the delta-cli binary** and does not affect the sandbox.

## Tech stack

- **Language**: Go 1.23+
- **CLI framework**: [Cobra](https://github.com/spf13/cobra)
- **Config**: JSON file (`~/.delta-infra/config.json`, mode 0600)
- **Output**: JSON envelope (AI-agent friendly, scriptable)
- **Distribution**: GitHub Release (tar.gz/zip) + npm wrapper
- **Architecture**: flat static command tree, Factory dependency injection, lazy initialization

## License

MIT
