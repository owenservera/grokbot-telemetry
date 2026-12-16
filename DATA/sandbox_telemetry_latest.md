# sandbox_telemetry_parse — 2026-12-16 14:54:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3732780 lines=8149
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3639 |
| `process_role_sample` | 3639 |
| `store_fuse_start` | 861 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3639} |
| `chromeGpuPssKb` | {'int': 3639} |
| `chromeOtherPssKb` | {'int': 3639} |
| `chromeProcesses` | {'int': 3639} |
| `chromeProfiles` | {'int': 3639} |
| `chromeRendererMaxPssKb` | {'int': 3639} |
| `chromeRendererPssKb` | {'int': 3639} |
| `chromeRenderers` | {'int': 3639} |
| `chromeTabs` | {'int': 3639} |
| `chromeTabsProbedProfiles` | {'int': 3639} |
| `chromeUtilityPssKb` | {'int': 3639} |
| `desktopPssKb` | {'int': 3639} |
| `hostPssKb` | {'int': 3639} |
| `kind` | {'str': 3639} |
| `memAvailableKb` | {'int': 3639} |
| `memTotalKb` | {'int': 3639} |
| `otherPssKb` | {'int': 3639} |
| `processes` | {'int': 3639} |
| `pssFallbackProcesses` | {'int': 3639} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3639} |
| `boundedLogPssKb` | {'int': 3639} |
| `boxNodeOtherPssKb` | {'int': 3639} |
| `cookiePersistPssKb` | {'int': 3639} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3639} |
| `execDaemonWindowProcesses` | {'int': 3639} |
| `execDaemonWindowPssKb` | {'int': 3639} |
| `kind` | {'str': 3639} |
| `playwrightServerPssKb` | {'int': 3639} |
| `playwrightWorkerPssKb` | {'int': 3639} |
| `sandHostPssKb` | {'int': 3639} |
| `sessionSyncPssKb` | {'int': 3639} |
| `supervisorPssKb` | {'int': 3639} |
| `uaGovernorPssKb` | {'int': 3639} |
| `unrecognizedNodeProcesses` | {'int': 3639} |
| `unrecognizedNodePssKb` | {'int': 3639} |
| `webBotAuthPssKb` | {'int': 3639} |
| `windowRouterPssKb` | {'int': 3639} |
| `xfcePanelPssKb` | {'int': 3639} |
| `xvfbPssKb` | {'int': 3639} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 861} |
| `kind` | {'str': 861} |
| `source` | {'str': 861} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3639 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
