# sandbox_telemetry_parse — 2026-12-17 04:45:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4372497 lines=9513
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4263 |
| `process_role_sample` | 4263 |
| `store_fuse_start` | 977 |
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
| `chromeBrowserPssKb` | {'int': 4263} |
| `chromeGpuPssKb` | {'int': 4263} |
| `chromeOtherPssKb` | {'int': 4263} |
| `chromeProcesses` | {'int': 4263} |
| `chromeProfiles` | {'int': 4263} |
| `chromeRendererMaxPssKb` | {'int': 4263} |
| `chromeRendererPssKb` | {'int': 4263} |
| `chromeRenderers` | {'int': 4263} |
| `chromeTabs` | {'int': 4263} |
| `chromeTabsProbedProfiles` | {'int': 4263} |
| `chromeUtilityPssKb` | {'int': 4263} |
| `desktopPssKb` | {'int': 4263} |
| `hostPssKb` | {'int': 4263} |
| `kind` | {'str': 4263} |
| `memAvailableKb` | {'int': 4263} |
| `memTotalKb` | {'int': 4263} |
| `otherPssKb` | {'int': 4263} |
| `processes` | {'int': 4263} |
| `pssFallbackProcesses` | {'int': 4263} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4263} |
| `boundedLogPssKb` | {'int': 4263} |
| `boxNodeOtherPssKb` | {'int': 4263} |
| `cookiePersistPssKb` | {'int': 4263} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4263} |
| `execDaemonWindowProcesses` | {'int': 4263} |
| `execDaemonWindowPssKb` | {'int': 4263} |
| `kind` | {'str': 4263} |
| `playwrightServerPssKb` | {'int': 4263} |
| `playwrightWorkerPssKb` | {'int': 4263} |
| `sandHostPssKb` | {'int': 4263} |
| `sessionSyncPssKb` | {'int': 4263} |
| `supervisorPssKb` | {'int': 4263} |
| `uaGovernorPssKb` | {'int': 4263} |
| `unrecognizedNodeProcesses` | {'int': 4263} |
| `unrecognizedNodePssKb` | {'int': 4263} |
| `webBotAuthPssKb` | {'int': 4263} |
| `windowRouterPssKb` | {'int': 4263} |
| `xfcePanelPssKb` | {'int': 4263} |
| `xvfbPssKb` | {'int': 4263} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 977} |
| `kind` | {'str': 977} |
| `source` | {'str': 977} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4263 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
