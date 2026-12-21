# sandbox_telemetry_parse — 2026-12-21 14:51:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6642532 lines=14412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6480 |
| `process_role_sample` | 6480 |
| `store_fuse_start` | 1440 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 6480} |
| `chromeGpuPssKb` | {'int': 6480} |
| `chromeOtherPssKb` | {'int': 6480} |
| `chromeProcesses` | {'int': 6480} |
| `chromeProfiles` | {'int': 6480} |
| `chromeRendererMaxPssKb` | {'int': 6480} |
| `chromeRendererPssKb` | {'int': 6480} |
| `chromeRenderers` | {'int': 6480} |
| `chromeTabs` | {'int': 6480} |
| `chromeTabsProbedProfiles` | {'int': 6480} |
| `chromeUtilityPssKb` | {'int': 6480} |
| `desktopPssKb` | {'int': 6480} |
| `hostPssKb` | {'int': 6480} |
| `kind` | {'str': 6480} |
| `memAvailableKb` | {'int': 6480} |
| `memTotalKb` | {'int': 6480} |
| `otherPssKb` | {'int': 6480} |
| `processes` | {'int': 6480} |
| `pssFallbackProcesses` | {'int': 6480} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6480} |
| `boundedLogPssKb` | {'int': 6480} |
| `boxNodeOtherPssKb` | {'int': 6480} |
| `cookiePersistPssKb` | {'int': 6480} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6480} |
| `execDaemonWindowProcesses` | {'int': 6480} |
| `execDaemonWindowPssKb` | {'int': 6480} |
| `kind` | {'str': 6480} |
| `playwrightServerPssKb` | {'int': 6480} |
| `playwrightWorkerPssKb` | {'int': 6480} |
| `sandHostPssKb` | {'int': 6480} |
| `sessionSyncPssKb` | {'int': 6480} |
| `supervisorPssKb` | {'int': 6480} |
| `uaGovernorPssKb` | {'int': 6480} |
| `unrecognizedNodeProcesses` | {'int': 6480} |
| `unrecognizedNodePssKb` | {'int': 6480} |
| `webBotAuthPssKb` | {'int': 6480} |
| `windowRouterPssKb` | {'int': 6480} |
| `xfcePanelPssKb` | {'int': 6480} |
| `xvfbPssKb` | {'int': 6480} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1440} |
| `kind` | {'str': 1440} |
| `source` | {'str': 1440} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6480 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
