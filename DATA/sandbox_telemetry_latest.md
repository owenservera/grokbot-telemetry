# sandbox_telemetry_parse — 2026-12-23 03:39:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8172924 lines=17732
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7972 |
| `process_role_sample` | 7972 |
| `store_fuse_start` | 1776 |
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
| `chromeBrowserPssKb` | {'int': 7972} |
| `chromeGpuPssKb` | {'int': 7972} |
| `chromeOtherPssKb` | {'int': 7972} |
| `chromeProcesses` | {'int': 7972} |
| `chromeProfiles` | {'int': 7972} |
| `chromeRendererMaxPssKb` | {'int': 7972} |
| `chromeRendererPssKb` | {'int': 7972} |
| `chromeRenderers` | {'int': 7972} |
| `chromeTabs` | {'int': 7972} |
| `chromeTabsProbedProfiles` | {'int': 7972} |
| `chromeUtilityPssKb` | {'int': 7972} |
| `desktopPssKb` | {'int': 7972} |
| `hostPssKb` | {'int': 7972} |
| `kind` | {'str': 7972} |
| `memAvailableKb` | {'int': 7972} |
| `memTotalKb` | {'int': 7972} |
| `otherPssKb` | {'int': 7972} |
| `processes` | {'int': 7972} |
| `pssFallbackProcesses` | {'int': 7972} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7972} |
| `boundedLogPssKb` | {'int': 7972} |
| `boxNodeOtherPssKb` | {'int': 7972} |
| `cookiePersistPssKb` | {'int': 7972} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7972} |
| `execDaemonWindowProcesses` | {'int': 7972} |
| `execDaemonWindowPssKb` | {'int': 7972} |
| `kind` | {'str': 7972} |
| `playwrightServerPssKb` | {'int': 7972} |
| `playwrightWorkerPssKb` | {'int': 7972} |
| `sandHostPssKb` | {'int': 7972} |
| `sessionSyncPssKb` | {'int': 7972} |
| `supervisorPssKb` | {'int': 7972} |
| `uaGovernorPssKb` | {'int': 7972} |
| `unrecognizedNodeProcesses` | {'int': 7972} |
| `unrecognizedNodePssKb` | {'int': 7972} |
| `webBotAuthPssKb` | {'int': 7972} |
| `windowRouterPssKb` | {'int': 7972} |
| `xfcePanelPssKb` | {'int': 7972} |
| `xvfbPssKb` | {'int': 7972} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1776} |
| `kind` | {'str': 1776} |
| `source` | {'str': 1776} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7972 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
