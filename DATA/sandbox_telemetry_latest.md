# sandbox_telemetry_parse — 2026-12-21 23:32:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7028082 lines=15237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6858 |
| `process_role_sample` | 6858 |
| `store_fuse_start` | 1509 |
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
| `chromeBrowserPssKb` | {'int': 6858} |
| `chromeGpuPssKb` | {'int': 6858} |
| `chromeOtherPssKb` | {'int': 6858} |
| `chromeProcesses` | {'int': 6858} |
| `chromeProfiles` | {'int': 6858} |
| `chromeRendererMaxPssKb` | {'int': 6858} |
| `chromeRendererPssKb` | {'int': 6858} |
| `chromeRenderers` | {'int': 6858} |
| `chromeTabs` | {'int': 6858} |
| `chromeTabsProbedProfiles` | {'int': 6858} |
| `chromeUtilityPssKb` | {'int': 6858} |
| `desktopPssKb` | {'int': 6858} |
| `hostPssKb` | {'int': 6858} |
| `kind` | {'str': 6858} |
| `memAvailableKb` | {'int': 6858} |
| `memTotalKb` | {'int': 6858} |
| `otherPssKb` | {'int': 6858} |
| `processes` | {'int': 6858} |
| `pssFallbackProcesses` | {'int': 6858} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6858} |
| `boundedLogPssKb` | {'int': 6858} |
| `boxNodeOtherPssKb` | {'int': 6858} |
| `cookiePersistPssKb` | {'int': 6858} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6858} |
| `execDaemonWindowProcesses` | {'int': 6858} |
| `execDaemonWindowPssKb` | {'int': 6858} |
| `kind` | {'str': 6858} |
| `playwrightServerPssKb` | {'int': 6858} |
| `playwrightWorkerPssKb` | {'int': 6858} |
| `sandHostPssKb` | {'int': 6858} |
| `sessionSyncPssKb` | {'int': 6858} |
| `supervisorPssKb` | {'int': 6858} |
| `uaGovernorPssKb` | {'int': 6858} |
| `unrecognizedNodeProcesses` | {'int': 6858} |
| `unrecognizedNodePssKb` | {'int': 6858} |
| `webBotAuthPssKb` | {'int': 6858} |
| `windowRouterPssKb` | {'int': 6858} |
| `xfcePanelPssKb` | {'int': 6858} |
| `xvfbPssKb` | {'int': 6858} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1509} |
| `kind` | {'str': 1509} |
| `source` | {'str': 1509} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6858 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
