# sandbox_telemetry_parse — 2026-12-22 17:49:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7773515 lines=16862
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7584 |
| `process_role_sample` | 7584 |
| `store_fuse_start` | 1682 |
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
| `chromeBrowserPssKb` | {'int': 7584} |
| `chromeGpuPssKb` | {'int': 7584} |
| `chromeOtherPssKb` | {'int': 7584} |
| `chromeProcesses` | {'int': 7584} |
| `chromeProfiles` | {'int': 7584} |
| `chromeRendererMaxPssKb` | {'int': 7584} |
| `chromeRendererPssKb` | {'int': 7584} |
| `chromeRenderers` | {'int': 7584} |
| `chromeTabs` | {'int': 7584} |
| `chromeTabsProbedProfiles` | {'int': 7584} |
| `chromeUtilityPssKb` | {'int': 7584} |
| `desktopPssKb` | {'int': 7584} |
| `hostPssKb` | {'int': 7584} |
| `kind` | {'str': 7584} |
| `memAvailableKb` | {'int': 7584} |
| `memTotalKb` | {'int': 7584} |
| `otherPssKb` | {'int': 7584} |
| `processes` | {'int': 7584} |
| `pssFallbackProcesses` | {'int': 7584} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7584} |
| `boundedLogPssKb` | {'int': 7584} |
| `boxNodeOtherPssKb` | {'int': 7584} |
| `cookiePersistPssKb` | {'int': 7584} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7584} |
| `execDaemonWindowProcesses` | {'int': 7584} |
| `execDaemonWindowPssKb` | {'int': 7584} |
| `kind` | {'str': 7584} |
| `playwrightServerPssKb` | {'int': 7584} |
| `playwrightWorkerPssKb` | {'int': 7584} |
| `sandHostPssKb` | {'int': 7584} |
| `sessionSyncPssKb` | {'int': 7584} |
| `supervisorPssKb` | {'int': 7584} |
| `uaGovernorPssKb` | {'int': 7584} |
| `unrecognizedNodeProcesses` | {'int': 7584} |
| `unrecognizedNodePssKb` | {'int': 7584} |
| `webBotAuthPssKb` | {'int': 7584} |
| `windowRouterPssKb` | {'int': 7584} |
| `xfcePanelPssKb` | {'int': 7584} |
| `xvfbPssKb` | {'int': 7584} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1682} |
| `kind` | {'str': 1682} |
| `source` | {'str': 1682} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7584 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
