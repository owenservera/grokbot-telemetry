# sandbox_telemetry_parse — 2026-12-17 18:48:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5027751 lines=10913
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4902 |
| `process_role_sample` | 4902 |
| `store_fuse_start` | 1099 |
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
| `chromeBrowserPssKb` | {'int': 4902} |
| `chromeGpuPssKb` | {'int': 4902} |
| `chromeOtherPssKb` | {'int': 4902} |
| `chromeProcesses` | {'int': 4902} |
| `chromeProfiles` | {'int': 4902} |
| `chromeRendererMaxPssKb` | {'int': 4902} |
| `chromeRendererPssKb` | {'int': 4902} |
| `chromeRenderers` | {'int': 4902} |
| `chromeTabs` | {'int': 4902} |
| `chromeTabsProbedProfiles` | {'int': 4902} |
| `chromeUtilityPssKb` | {'int': 4902} |
| `desktopPssKb` | {'int': 4902} |
| `hostPssKb` | {'int': 4902} |
| `kind` | {'str': 4902} |
| `memAvailableKb` | {'int': 4902} |
| `memTotalKb` | {'int': 4902} |
| `otherPssKb` | {'int': 4902} |
| `processes` | {'int': 4902} |
| `pssFallbackProcesses` | {'int': 4902} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4902} |
| `boundedLogPssKb` | {'int': 4902} |
| `boxNodeOtherPssKb` | {'int': 4902} |
| `cookiePersistPssKb` | {'int': 4902} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4902} |
| `execDaemonWindowProcesses` | {'int': 4902} |
| `execDaemonWindowPssKb` | {'int': 4902} |
| `kind` | {'str': 4902} |
| `playwrightServerPssKb` | {'int': 4902} |
| `playwrightWorkerPssKb` | {'int': 4902} |
| `sandHostPssKb` | {'int': 4902} |
| `sessionSyncPssKb` | {'int': 4902} |
| `supervisorPssKb` | {'int': 4902} |
| `uaGovernorPssKb` | {'int': 4902} |
| `unrecognizedNodeProcesses` | {'int': 4902} |
| `unrecognizedNodePssKb` | {'int': 4902} |
| `webBotAuthPssKb` | {'int': 4902} |
| `windowRouterPssKb` | {'int': 4902} |
| `xfcePanelPssKb` | {'int': 4902} |
| `xvfbPssKb` | {'int': 4902} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1099} |
| `kind` | {'str': 1099} |
| `source` | {'str': 1099} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4902 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
