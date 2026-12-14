# sandbox_telemetry_parse — 2026-12-14 22:55:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1996837 lines=4401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1949 |
| `process_role_sample` | 1949 |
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
| `chromeBrowserPssKb` | {'int': 1949} |
| `chromeGpuPssKb` | {'int': 1949} |
| `chromeOtherPssKb` | {'int': 1949} |
| `chromeProcesses` | {'int': 1949} |
| `chromeProfiles` | {'int': 1949} |
| `chromeRendererMaxPssKb` | {'int': 1949} |
| `chromeRendererPssKb` | {'int': 1949} |
| `chromeRenderers` | {'int': 1949} |
| `chromeTabs` | {'int': 1949} |
| `chromeTabsProbedProfiles` | {'int': 1949} |
| `chromeUtilityPssKb` | {'int': 1949} |
| `desktopPssKb` | {'int': 1949} |
| `hostPssKb` | {'int': 1949} |
| `kind` | {'str': 1949} |
| `memAvailableKb` | {'int': 1949} |
| `memTotalKb` | {'int': 1949} |
| `otherPssKb` | {'int': 1949} |
| `processes` | {'int': 1949} |
| `pssFallbackProcesses` | {'int': 1949} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1949} |
| `boundedLogPssKb` | {'int': 1949} |
| `boxNodeOtherPssKb` | {'int': 1949} |
| `cookiePersistPssKb` | {'int': 1949} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1949} |
| `execDaemonWindowProcesses` | {'int': 1949} |
| `execDaemonWindowPssKb` | {'int': 1949} |
| `kind` | {'str': 1949} |
| `playwrightServerPssKb` | {'int': 1949} |
| `playwrightWorkerPssKb` | {'int': 1949} |
| `sandHostPssKb` | {'int': 1949} |
| `sessionSyncPssKb` | {'int': 1949} |
| `supervisorPssKb` | {'int': 1949} |
| `uaGovernorPssKb` | {'int': 1949} |
| `unrecognizedNodeProcesses` | {'int': 1949} |
| `unrecognizedNodePssKb` | {'int': 1949} |
| `webBotAuthPssKb` | {'int': 1949} |
| `windowRouterPssKb` | {'int': 1949} |
| `xfcePanelPssKb` | {'int': 1949} |
| `xvfbPssKb` | {'int': 1949} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1949 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
