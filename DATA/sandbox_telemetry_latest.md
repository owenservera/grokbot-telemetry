# sandbox_telemetry_parse — 2026-12-17 19:48:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5068106 lines=11004
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4941 |
| `process_role_sample` | 4941 |
| `store_fuse_start` | 1112 |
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
| `chromeBrowserPssKb` | {'int': 4941} |
| `chromeGpuPssKb` | {'int': 4941} |
| `chromeOtherPssKb` | {'int': 4941} |
| `chromeProcesses` | {'int': 4941} |
| `chromeProfiles` | {'int': 4941} |
| `chromeRendererMaxPssKb` | {'int': 4941} |
| `chromeRendererPssKb` | {'int': 4941} |
| `chromeRenderers` | {'int': 4941} |
| `chromeTabs` | {'int': 4941} |
| `chromeTabsProbedProfiles` | {'int': 4941} |
| `chromeUtilityPssKb` | {'int': 4941} |
| `desktopPssKb` | {'int': 4941} |
| `hostPssKb` | {'int': 4941} |
| `kind` | {'str': 4941} |
| `memAvailableKb` | {'int': 4941} |
| `memTotalKb` | {'int': 4941} |
| `otherPssKb` | {'int': 4941} |
| `processes` | {'int': 4941} |
| `pssFallbackProcesses` | {'int': 4941} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4941} |
| `boundedLogPssKb` | {'int': 4941} |
| `boxNodeOtherPssKb` | {'int': 4941} |
| `cookiePersistPssKb` | {'int': 4941} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4941} |
| `execDaemonWindowProcesses` | {'int': 4941} |
| `execDaemonWindowPssKb` | {'int': 4941} |
| `kind` | {'str': 4941} |
| `playwrightServerPssKb` | {'int': 4941} |
| `playwrightWorkerPssKb` | {'int': 4941} |
| `sandHostPssKb` | {'int': 4941} |
| `sessionSyncPssKb` | {'int': 4941} |
| `supervisorPssKb` | {'int': 4941} |
| `uaGovernorPssKb` | {'int': 4941} |
| `unrecognizedNodeProcesses` | {'int': 4941} |
| `unrecognizedNodePssKb` | {'int': 4941} |
| `webBotAuthPssKb` | {'int': 4941} |
| `windowRouterPssKb` | {'int': 4941} |
| `xfcePanelPssKb` | {'int': 4941} |
| `xvfbPssKb` | {'int': 4941} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1112} |
| `kind` | {'str': 1112} |
| `source` | {'str': 1112} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4941 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
