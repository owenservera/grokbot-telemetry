# sandbox_telemetry_parse — 2026-12-18 17:12:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5981828 lines=12980
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5834 |
| `process_role_sample` | 5834 |
| `store_fuse_start` | 1302 |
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
| `chromeBrowserPssKb` | {'int': 5834} |
| `chromeGpuPssKb` | {'int': 5834} |
| `chromeOtherPssKb` | {'int': 5834} |
| `chromeProcesses` | {'int': 5834} |
| `chromeProfiles` | {'int': 5834} |
| `chromeRendererMaxPssKb` | {'int': 5834} |
| `chromeRendererPssKb` | {'int': 5834} |
| `chromeRenderers` | {'int': 5834} |
| `chromeTabs` | {'int': 5834} |
| `chromeTabsProbedProfiles` | {'int': 5834} |
| `chromeUtilityPssKb` | {'int': 5834} |
| `desktopPssKb` | {'int': 5834} |
| `hostPssKb` | {'int': 5834} |
| `kind` | {'str': 5834} |
| `memAvailableKb` | {'int': 5834} |
| `memTotalKb` | {'int': 5834} |
| `otherPssKb` | {'int': 5834} |
| `processes` | {'int': 5834} |
| `pssFallbackProcesses` | {'int': 5834} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5834} |
| `boundedLogPssKb` | {'int': 5834} |
| `boxNodeOtherPssKb` | {'int': 5834} |
| `cookiePersistPssKb` | {'int': 5834} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5834} |
| `execDaemonWindowProcesses` | {'int': 5834} |
| `execDaemonWindowPssKb` | {'int': 5834} |
| `kind` | {'str': 5834} |
| `playwrightServerPssKb` | {'int': 5834} |
| `playwrightWorkerPssKb` | {'int': 5834} |
| `sandHostPssKb` | {'int': 5834} |
| `sessionSyncPssKb` | {'int': 5834} |
| `supervisorPssKb` | {'int': 5834} |
| `uaGovernorPssKb` | {'int': 5834} |
| `unrecognizedNodeProcesses` | {'int': 5834} |
| `unrecognizedNodePssKb` | {'int': 5834} |
| `webBotAuthPssKb` | {'int': 5834} |
| `windowRouterPssKb` | {'int': 5834} |
| `xfcePanelPssKb` | {'int': 5834} |
| `xvfbPssKb` | {'int': 5834} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1302} |
| `kind` | {'str': 1302} |
| `source` | {'str': 1302} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5834 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
