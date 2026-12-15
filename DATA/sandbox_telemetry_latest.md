# sandbox_telemetry_parse — 2026-12-15 04:07:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2224237 lines=4887
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2171 |
| `process_role_sample` | 2171 |
| `store_fuse_start` | 537 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2171} |
| `chromeGpuPssKb` | {'int': 2171} |
| `chromeOtherPssKb` | {'int': 2171} |
| `chromeProcesses` | {'int': 2171} |
| `chromeProfiles` | {'int': 2171} |
| `chromeRendererMaxPssKb` | {'int': 2171} |
| `chromeRendererPssKb` | {'int': 2171} |
| `chromeRenderers` | {'int': 2171} |
| `chromeTabs` | {'int': 2171} |
| `chromeTabsProbedProfiles` | {'int': 2171} |
| `chromeUtilityPssKb` | {'int': 2171} |
| `desktopPssKb` | {'int': 2171} |
| `hostPssKb` | {'int': 2171} |
| `kind` | {'str': 2171} |
| `memAvailableKb` | {'int': 2171} |
| `memTotalKb` | {'int': 2171} |
| `otherPssKb` | {'int': 2171} |
| `processes` | {'int': 2171} |
| `pssFallbackProcesses` | {'int': 2171} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2171} |
| `boundedLogPssKb` | {'int': 2171} |
| `boxNodeOtherPssKb` | {'int': 2171} |
| `cookiePersistPssKb` | {'int': 2171} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2171} |
| `execDaemonWindowProcesses` | {'int': 2171} |
| `execDaemonWindowPssKb` | {'int': 2171} |
| `kind` | {'str': 2171} |
| `playwrightServerPssKb` | {'int': 2171} |
| `playwrightWorkerPssKb` | {'int': 2171} |
| `sandHostPssKb` | {'int': 2171} |
| `sessionSyncPssKb` | {'int': 2171} |
| `supervisorPssKb` | {'int': 2171} |
| `uaGovernorPssKb` | {'int': 2171} |
| `unrecognizedNodeProcesses` | {'int': 2171} |
| `unrecognizedNodePssKb` | {'int': 2171} |
| `webBotAuthPssKb` | {'int': 2171} |
| `windowRouterPssKb` | {'int': 2171} |
| `xfcePanelPssKb` | {'int': 2171} |
| `xvfbPssKb` | {'int': 2171} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 537} |
| `kind` | {'str': 537} |
| `source` | {'str': 537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2171 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
