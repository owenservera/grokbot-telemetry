# sandbox_telemetry_parse — 2026-12-14 23:11:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2014008 lines=4435
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1966 |
| `process_role_sample` | 1966 |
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
| `chromeBrowserPssKb` | {'int': 1966} |
| `chromeGpuPssKb` | {'int': 1966} |
| `chromeOtherPssKb` | {'int': 1966} |
| `chromeProcesses` | {'int': 1966} |
| `chromeProfiles` | {'int': 1966} |
| `chromeRendererMaxPssKb` | {'int': 1966} |
| `chromeRendererPssKb` | {'int': 1966} |
| `chromeRenderers` | {'int': 1966} |
| `chromeTabs` | {'int': 1966} |
| `chromeTabsProbedProfiles` | {'int': 1966} |
| `chromeUtilityPssKb` | {'int': 1966} |
| `desktopPssKb` | {'int': 1966} |
| `hostPssKb` | {'int': 1966} |
| `kind` | {'str': 1966} |
| `memAvailableKb` | {'int': 1966} |
| `memTotalKb` | {'int': 1966} |
| `otherPssKb` | {'int': 1966} |
| `processes` | {'int': 1966} |
| `pssFallbackProcesses` | {'int': 1966} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1966} |
| `boundedLogPssKb` | {'int': 1966} |
| `boxNodeOtherPssKb` | {'int': 1966} |
| `cookiePersistPssKb` | {'int': 1966} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1966} |
| `execDaemonWindowProcesses` | {'int': 1966} |
| `execDaemonWindowPssKb` | {'int': 1966} |
| `kind` | {'str': 1966} |
| `playwrightServerPssKb` | {'int': 1966} |
| `playwrightWorkerPssKb` | {'int': 1966} |
| `sandHostPssKb` | {'int': 1966} |
| `sessionSyncPssKb` | {'int': 1966} |
| `supervisorPssKb` | {'int': 1966} |
| `uaGovernorPssKb` | {'int': 1966} |
| `unrecognizedNodeProcesses` | {'int': 1966} |
| `unrecognizedNodePssKb` | {'int': 1966} |
| `webBotAuthPssKb` | {'int': 1966} |
| `windowRouterPssKb` | {'int': 1966} |
| `xfcePanelPssKb` | {'int': 1966} |
| `xvfbPssKb` | {'int': 1966} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1966 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
