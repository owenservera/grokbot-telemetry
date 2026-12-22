# sandbox_telemetry_parse — 2026-12-22 03:28:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7192835 lines=15597
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7019 |
| `process_role_sample` | 7019 |
| `store_fuse_start` | 1547 |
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
| `chromeBrowserPssKb` | {'int': 7019} |
| `chromeGpuPssKb` | {'int': 7019} |
| `chromeOtherPssKb` | {'int': 7019} |
| `chromeProcesses` | {'int': 7019} |
| `chromeProfiles` | {'int': 7019} |
| `chromeRendererMaxPssKb` | {'int': 7019} |
| `chromeRendererPssKb` | {'int': 7019} |
| `chromeRenderers` | {'int': 7019} |
| `chromeTabs` | {'int': 7019} |
| `chromeTabsProbedProfiles` | {'int': 7019} |
| `chromeUtilityPssKb` | {'int': 7019} |
| `desktopPssKb` | {'int': 7019} |
| `hostPssKb` | {'int': 7019} |
| `kind` | {'str': 7019} |
| `memAvailableKb` | {'int': 7019} |
| `memTotalKb` | {'int': 7019} |
| `otherPssKb` | {'int': 7019} |
| `processes` | {'int': 7019} |
| `pssFallbackProcesses` | {'int': 7019} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7019} |
| `boundedLogPssKb` | {'int': 7019} |
| `boxNodeOtherPssKb` | {'int': 7019} |
| `cookiePersistPssKb` | {'int': 7019} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7019} |
| `execDaemonWindowProcesses` | {'int': 7019} |
| `execDaemonWindowPssKb` | {'int': 7019} |
| `kind` | {'str': 7019} |
| `playwrightServerPssKb` | {'int': 7019} |
| `playwrightWorkerPssKb` | {'int': 7019} |
| `sandHostPssKb` | {'int': 7019} |
| `sessionSyncPssKb` | {'int': 7019} |
| `supervisorPssKb` | {'int': 7019} |
| `uaGovernorPssKb` | {'int': 7019} |
| `unrecognizedNodeProcesses` | {'int': 7019} |
| `unrecognizedNodePssKb` | {'int': 7019} |
| `webBotAuthPssKb` | {'int': 7019} |
| `windowRouterPssKb` | {'int': 7019} |
| `xfcePanelPssKb` | {'int': 7019} |
| `xvfbPssKb` | {'int': 7019} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1547} |
| `kind` | {'str': 1547} |
| `source` | {'str': 1547} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7019 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
