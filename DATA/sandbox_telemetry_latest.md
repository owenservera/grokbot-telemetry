# sandbox_telemetry_parse — 2026-12-17 23:18:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5218227 lines=11330
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5087 |
| `process_role_sample` | 5087 |
| `store_fuse_start` | 1146 |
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
| `chromeBrowserPssKb` | {'int': 5087} |
| `chromeGpuPssKb` | {'int': 5087} |
| `chromeOtherPssKb` | {'int': 5087} |
| `chromeProcesses` | {'int': 5087} |
| `chromeProfiles` | {'int': 5087} |
| `chromeRendererMaxPssKb` | {'int': 5087} |
| `chromeRendererPssKb` | {'int': 5087} |
| `chromeRenderers` | {'int': 5087} |
| `chromeTabs` | {'int': 5087} |
| `chromeTabsProbedProfiles` | {'int': 5087} |
| `chromeUtilityPssKb` | {'int': 5087} |
| `desktopPssKb` | {'int': 5087} |
| `hostPssKb` | {'int': 5087} |
| `kind` | {'str': 5087} |
| `memAvailableKb` | {'int': 5087} |
| `memTotalKb` | {'int': 5087} |
| `otherPssKb` | {'int': 5087} |
| `processes` | {'int': 5087} |
| `pssFallbackProcesses` | {'int': 5087} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5087} |
| `boundedLogPssKb` | {'int': 5087} |
| `boxNodeOtherPssKb` | {'int': 5087} |
| `cookiePersistPssKb` | {'int': 5087} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5087} |
| `execDaemonWindowProcesses` | {'int': 5087} |
| `execDaemonWindowPssKb` | {'int': 5087} |
| `kind` | {'str': 5087} |
| `playwrightServerPssKb` | {'int': 5087} |
| `playwrightWorkerPssKb` | {'int': 5087} |
| `sandHostPssKb` | {'int': 5087} |
| `sessionSyncPssKb` | {'int': 5087} |
| `supervisorPssKb` | {'int': 5087} |
| `uaGovernorPssKb` | {'int': 5087} |
| `unrecognizedNodeProcesses` | {'int': 5087} |
| `unrecognizedNodePssKb` | {'int': 5087} |
| `webBotAuthPssKb` | {'int': 5087} |
| `windowRouterPssKb` | {'int': 5087} |
| `xfcePanelPssKb` | {'int': 5087} |
| `xvfbPssKb` | {'int': 5087} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1146} |
| `kind` | {'str': 1146} |
| `source` | {'str': 1146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5087 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
