# sandbox_telemetry_parse — 2026-12-17 16:41:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4930340 lines=10705
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4807 |
| `process_role_sample` | 4807 |
| `store_fuse_start` | 1081 |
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
| `chromeBrowserPssKb` | {'int': 4807} |
| `chromeGpuPssKb` | {'int': 4807} |
| `chromeOtherPssKb` | {'int': 4807} |
| `chromeProcesses` | {'int': 4807} |
| `chromeProfiles` | {'int': 4807} |
| `chromeRendererMaxPssKb` | {'int': 4807} |
| `chromeRendererPssKb` | {'int': 4807} |
| `chromeRenderers` | {'int': 4807} |
| `chromeTabs` | {'int': 4807} |
| `chromeTabsProbedProfiles` | {'int': 4807} |
| `chromeUtilityPssKb` | {'int': 4807} |
| `desktopPssKb` | {'int': 4807} |
| `hostPssKb` | {'int': 4807} |
| `kind` | {'str': 4807} |
| `memAvailableKb` | {'int': 4807} |
| `memTotalKb` | {'int': 4807} |
| `otherPssKb` | {'int': 4807} |
| `processes` | {'int': 4807} |
| `pssFallbackProcesses` | {'int': 4807} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4807} |
| `boundedLogPssKb` | {'int': 4807} |
| `boxNodeOtherPssKb` | {'int': 4807} |
| `cookiePersistPssKb` | {'int': 4807} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4807} |
| `execDaemonWindowProcesses` | {'int': 4807} |
| `execDaemonWindowPssKb` | {'int': 4807} |
| `kind` | {'str': 4807} |
| `playwrightServerPssKb` | {'int': 4807} |
| `playwrightWorkerPssKb` | {'int': 4807} |
| `sandHostPssKb` | {'int': 4807} |
| `sessionSyncPssKb` | {'int': 4807} |
| `supervisorPssKb` | {'int': 4807} |
| `uaGovernorPssKb` | {'int': 4807} |
| `unrecognizedNodeProcesses` | {'int': 4807} |
| `unrecognizedNodePssKb` | {'int': 4807} |
| `webBotAuthPssKb` | {'int': 4807} |
| `windowRouterPssKb` | {'int': 4807} |
| `xfcePanelPssKb` | {'int': 4807} |
| `xvfbPssKb` | {'int': 4807} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1081} |
| `kind` | {'str': 1081} |
| `source` | {'str': 1081} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4807 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
