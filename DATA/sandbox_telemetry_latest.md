# sandbox_telemetry_parse — 2026-12-21 19:27:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6839679 lines=14836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6673 |
| `process_role_sample` | 6673 |
| `store_fuse_start` | 1478 |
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
| `chromeBrowserPssKb` | {'int': 6673} |
| `chromeGpuPssKb` | {'int': 6673} |
| `chromeOtherPssKb` | {'int': 6673} |
| `chromeProcesses` | {'int': 6673} |
| `chromeProfiles` | {'int': 6673} |
| `chromeRendererMaxPssKb` | {'int': 6673} |
| `chromeRendererPssKb` | {'int': 6673} |
| `chromeRenderers` | {'int': 6673} |
| `chromeTabs` | {'int': 6673} |
| `chromeTabsProbedProfiles` | {'int': 6673} |
| `chromeUtilityPssKb` | {'int': 6673} |
| `desktopPssKb` | {'int': 6673} |
| `hostPssKb` | {'int': 6673} |
| `kind` | {'str': 6673} |
| `memAvailableKb` | {'int': 6673} |
| `memTotalKb` | {'int': 6673} |
| `otherPssKb` | {'int': 6673} |
| `processes` | {'int': 6673} |
| `pssFallbackProcesses` | {'int': 6673} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6673} |
| `boundedLogPssKb` | {'int': 6673} |
| `boxNodeOtherPssKb` | {'int': 6673} |
| `cookiePersistPssKb` | {'int': 6673} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6673} |
| `execDaemonWindowProcesses` | {'int': 6673} |
| `execDaemonWindowPssKb` | {'int': 6673} |
| `kind` | {'str': 6673} |
| `playwrightServerPssKb` | {'int': 6673} |
| `playwrightWorkerPssKb` | {'int': 6673} |
| `sandHostPssKb` | {'int': 6673} |
| `sessionSyncPssKb` | {'int': 6673} |
| `supervisorPssKb` | {'int': 6673} |
| `uaGovernorPssKb` | {'int': 6673} |
| `unrecognizedNodeProcesses` | {'int': 6673} |
| `unrecognizedNodePssKb` | {'int': 6673} |
| `webBotAuthPssKb` | {'int': 6673} |
| `windowRouterPssKb` | {'int': 6673} |
| `xfcePanelPssKb` | {'int': 6673} |
| `xvfbPssKb` | {'int': 6673} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1478} |
| `kind` | {'str': 1478} |
| `source` | {'str': 1478} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6673 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
