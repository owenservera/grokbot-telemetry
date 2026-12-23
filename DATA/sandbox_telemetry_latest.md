# sandbox_telemetry_parse — 2026-12-23 03:40:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8173936 lines=17734
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7973 |
| `process_role_sample` | 7973 |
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
| `chromeBrowserPssKb` | {'int': 7973} |
| `chromeGpuPssKb` | {'int': 7973} |
| `chromeOtherPssKb` | {'int': 7973} |
| `chromeProcesses` | {'int': 7973} |
| `chromeProfiles` | {'int': 7973} |
| `chromeRendererMaxPssKb` | {'int': 7973} |
| `chromeRendererPssKb` | {'int': 7973} |
| `chromeRenderers` | {'int': 7973} |
| `chromeTabs` | {'int': 7973} |
| `chromeTabsProbedProfiles` | {'int': 7973} |
| `chromeUtilityPssKb` | {'int': 7973} |
| `desktopPssKb` | {'int': 7973} |
| `hostPssKb` | {'int': 7973} |
| `kind` | {'str': 7973} |
| `memAvailableKb` | {'int': 7973} |
| `memTotalKb` | {'int': 7973} |
| `otherPssKb` | {'int': 7973} |
| `processes` | {'int': 7973} |
| `pssFallbackProcesses` | {'int': 7973} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7973} |
| `boundedLogPssKb` | {'int': 7973} |
| `boxNodeOtherPssKb` | {'int': 7973} |
| `cookiePersistPssKb` | {'int': 7973} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7973} |
| `execDaemonWindowProcesses` | {'int': 7973} |
| `execDaemonWindowPssKb` | {'int': 7973} |
| `kind` | {'str': 7973} |
| `playwrightServerPssKb` | {'int': 7973} |
| `playwrightWorkerPssKb` | {'int': 7973} |
| `sandHostPssKb` | {'int': 7973} |
| `sessionSyncPssKb` | {'int': 7973} |
| `supervisorPssKb` | {'int': 7973} |
| `uaGovernorPssKb` | {'int': 7973} |
| `unrecognizedNodeProcesses` | {'int': 7973} |
| `unrecognizedNodePssKb` | {'int': 7973} |
| `webBotAuthPssKb` | {'int': 7973} |
| `windowRouterPssKb` | {'int': 7973} |
| `xfcePanelPssKb` | {'int': 7973} |
| `xvfbPssKb` | {'int': 7973} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1776} |
| `kind` | {'str': 1776} |
| `source` | {'str': 1776} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7973 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
