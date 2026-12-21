# sandbox_telemetry_parse — 2026-12-21 16:09:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6693692 lines=14523
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6530 |
| `process_role_sample` | 6530 |
| `store_fuse_start` | 1451 |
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
| `chromeBrowserPssKb` | {'int': 6530} |
| `chromeGpuPssKb` | {'int': 6530} |
| `chromeOtherPssKb` | {'int': 6530} |
| `chromeProcesses` | {'int': 6530} |
| `chromeProfiles` | {'int': 6530} |
| `chromeRendererMaxPssKb` | {'int': 6530} |
| `chromeRendererPssKb` | {'int': 6530} |
| `chromeRenderers` | {'int': 6530} |
| `chromeTabs` | {'int': 6530} |
| `chromeTabsProbedProfiles` | {'int': 6530} |
| `chromeUtilityPssKb` | {'int': 6530} |
| `desktopPssKb` | {'int': 6530} |
| `hostPssKb` | {'int': 6530} |
| `kind` | {'str': 6530} |
| `memAvailableKb` | {'int': 6530} |
| `memTotalKb` | {'int': 6530} |
| `otherPssKb` | {'int': 6530} |
| `processes` | {'int': 6530} |
| `pssFallbackProcesses` | {'int': 6530} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6530} |
| `boundedLogPssKb` | {'int': 6530} |
| `boxNodeOtherPssKb` | {'int': 6530} |
| `cookiePersistPssKb` | {'int': 6530} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6530} |
| `execDaemonWindowProcesses` | {'int': 6530} |
| `execDaemonWindowPssKb` | {'int': 6530} |
| `kind` | {'str': 6530} |
| `playwrightServerPssKb` | {'int': 6530} |
| `playwrightWorkerPssKb` | {'int': 6530} |
| `sandHostPssKb` | {'int': 6530} |
| `sessionSyncPssKb` | {'int': 6530} |
| `supervisorPssKb` | {'int': 6530} |
| `uaGovernorPssKb` | {'int': 6530} |
| `unrecognizedNodeProcesses` | {'int': 6530} |
| `unrecognizedNodePssKb` | {'int': 6530} |
| `webBotAuthPssKb` | {'int': 6530} |
| `windowRouterPssKb` | {'int': 6530} |
| `xfcePanelPssKb` | {'int': 6530} |
| `xvfbPssKb` | {'int': 6530} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1451} |
| `kind` | {'str': 1451} |
| `source` | {'str': 1451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6530 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
