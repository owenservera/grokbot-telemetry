# sandbox_telemetry_parse — 2026-12-14 23:02:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2003907 lines=4415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1956 |
| `process_role_sample` | 1956 |
| `store_fuse_start` | 495 |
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
| `chromeBrowserPssKb` | {'int': 1956} |
| `chromeGpuPssKb` | {'int': 1956} |
| `chromeOtherPssKb` | {'int': 1956} |
| `chromeProcesses` | {'int': 1956} |
| `chromeProfiles` | {'int': 1956} |
| `chromeRendererMaxPssKb` | {'int': 1956} |
| `chromeRendererPssKb` | {'int': 1956} |
| `chromeRenderers` | {'int': 1956} |
| `chromeTabs` | {'int': 1956} |
| `chromeTabsProbedProfiles` | {'int': 1956} |
| `chromeUtilityPssKb` | {'int': 1956} |
| `desktopPssKb` | {'int': 1956} |
| `hostPssKb` | {'int': 1956} |
| `kind` | {'str': 1956} |
| `memAvailableKb` | {'int': 1956} |
| `memTotalKb` | {'int': 1956} |
| `otherPssKb` | {'int': 1956} |
| `processes` | {'int': 1956} |
| `pssFallbackProcesses` | {'int': 1956} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1956} |
| `boundedLogPssKb` | {'int': 1956} |
| `boxNodeOtherPssKb` | {'int': 1956} |
| `cookiePersistPssKb` | {'int': 1956} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1956} |
| `execDaemonWindowProcesses` | {'int': 1956} |
| `execDaemonWindowPssKb` | {'int': 1956} |
| `kind` | {'str': 1956} |
| `playwrightServerPssKb` | {'int': 1956} |
| `playwrightWorkerPssKb` | {'int': 1956} |
| `sandHostPssKb` | {'int': 1956} |
| `sessionSyncPssKb` | {'int': 1956} |
| `supervisorPssKb` | {'int': 1956} |
| `uaGovernorPssKb` | {'int': 1956} |
| `unrecognizedNodeProcesses` | {'int': 1956} |
| `unrecognizedNodePssKb` | {'int': 1956} |
| `webBotAuthPssKb` | {'int': 1956} |
| `windowRouterPssKb` | {'int': 1956} |
| `xfcePanelPssKb` | {'int': 1956} |
| `xvfbPssKb` | {'int': 1956} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1956 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
