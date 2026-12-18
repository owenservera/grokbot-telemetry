# sandbox_telemetry_parse — 2026-12-18 17:49:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6006561 lines=13036
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5858 |
| `process_role_sample` | 5858 |
| `store_fuse_start` | 1310 |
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
| `chromeBrowserPssKb` | {'int': 5858} |
| `chromeGpuPssKb` | {'int': 5858} |
| `chromeOtherPssKb` | {'int': 5858} |
| `chromeProcesses` | {'int': 5858} |
| `chromeProfiles` | {'int': 5858} |
| `chromeRendererMaxPssKb` | {'int': 5858} |
| `chromeRendererPssKb` | {'int': 5858} |
| `chromeRenderers` | {'int': 5858} |
| `chromeTabs` | {'int': 5858} |
| `chromeTabsProbedProfiles` | {'int': 5858} |
| `chromeUtilityPssKb` | {'int': 5858} |
| `desktopPssKb` | {'int': 5858} |
| `hostPssKb` | {'int': 5858} |
| `kind` | {'str': 5858} |
| `memAvailableKb` | {'int': 5858} |
| `memTotalKb` | {'int': 5858} |
| `otherPssKb` | {'int': 5858} |
| `processes` | {'int': 5858} |
| `pssFallbackProcesses` | {'int': 5858} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5858} |
| `boundedLogPssKb` | {'int': 5858} |
| `boxNodeOtherPssKb` | {'int': 5858} |
| `cookiePersistPssKb` | {'int': 5858} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5858} |
| `execDaemonWindowProcesses` | {'int': 5858} |
| `execDaemonWindowPssKb` | {'int': 5858} |
| `kind` | {'str': 5858} |
| `playwrightServerPssKb` | {'int': 5858} |
| `playwrightWorkerPssKb` | {'int': 5858} |
| `sandHostPssKb` | {'int': 5858} |
| `sessionSyncPssKb` | {'int': 5858} |
| `supervisorPssKb` | {'int': 5858} |
| `uaGovernorPssKb` | {'int': 5858} |
| `unrecognizedNodeProcesses` | {'int': 5858} |
| `unrecognizedNodePssKb` | {'int': 5858} |
| `webBotAuthPssKb` | {'int': 5858} |
| `windowRouterPssKb` | {'int': 5858} |
| `xfcePanelPssKb` | {'int': 5858} |
| `xvfbPssKb` | {'int': 5858} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1310} |
| `kind` | {'str': 1310} |
| `source` | {'str': 1310} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5858 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
