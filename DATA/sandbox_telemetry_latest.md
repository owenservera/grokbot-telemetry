# sandbox_telemetry_parse — 2026-12-31 08:04:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4357394 lines=6200
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2812 |
| `process_role_sample` | 2812 |
| `store_fuse_start` | 564 |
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
| `chromeBrowserPssKb` | {'int': 2812} |
| `chromeGpuPssKb` | {'int': 2812} |
| `chromeOtherPssKb` | {'int': 2812} |
| `chromeProcesses` | {'int': 2812} |
| `chromeProfiles` | {'int': 2812} |
| `chromeRendererMaxPssKb` | {'int': 2812} |
| `chromeRendererPssKb` | {'int': 2812} |
| `chromeRenderers` | {'int': 2812} |
| `chromeTabs` | {'int': 2812} |
| `chromeTabsProbedProfiles` | {'int': 2812} |
| `chromeUtilityPssKb` | {'int': 2812} |
| `desktopPssKb` | {'int': 2812} |
| `hostPssKb` | {'int': 2812} |
| `initMode` | {'str': 2812} |
| `kind` | {'str': 2812} |
| `memAvailableKb` | {'int': 2812} |
| `memTotalKb` | {'int': 2812} |
| `memoryTuning` | {'bool': 2812} |
| `otherPssKb` | {'int': 2812} |
| `processes` | {'int': 2812} |
| `pssFallbackProcesses` | {'int': 2812} |
| `pssShmemKb` | {'int': 2812} |
| `shmemKb` | {'int': 2812} |
| `systemdProcesses` | {'int': 2812} |
| `systemdPssKb` | {'int': 2812} |
| `tmpfsDevShmKb` | {'int': 2812} |
| `tmpfsOtherKb` | {'int': 2812} |
| `tmpfsRunKb` | {'int': 2812} |
| `tmpfsRunUserKb` | {'int': 2812} |
| `tmpfsTailnetKb` | {'int': 2812} |
| `tmpfsTotalUsedKb` | {'int': 2812} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2812} |
| `boundedLogPssKb` | {'int': 2812} |
| `boxNodeOtherPssKb` | {'int': 2812} |
| `boxSystemPssKb` | {'int': 2812} |
| `cookiePersistPssKb` | {'int': 2812} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2812} |
| `desktopOtherPssKb` | {'int': 2812} |
| `egressTunnelPssKb` | {'int': 2812} |
| `execDaemonPrimaryPssKb` | {'int': 2812} |
| `execDaemonWindowProcesses` | {'int': 2812} |
| `execDaemonWindowPssKb` | {'int': 2812} |
| `exitWatchPssKb` | {'int': 2812} |
| `kind` | {'str': 2812} |
| `memoryTuning` | {'bool': 2812} |
| `memoryWatchPssKb` | {'int': 2812} |
| `picomPssKb` | {'int': 2812} |
| `playwrightServerPssKb` | {'int': 2812} |
| `playwrightWorkerPssKb` | {'int': 2812} |
| `sandHostPssKb` | {'int': 2812} |
| `sessionSyncPssKb` | {'int': 2812} |
| `storeFusePssKb` | {'int': 2812} |
| `supervisorPssKb` | {'int': 2812} |
| `systemdJournaldPssKb` | {'int': 2812} |
| `systemdOtherPssKb` | {'int': 2812} |
| `trustAnchorsPssKb` | {'int': 2812} |
| `uaGovernorPssKb` | {'int': 2812} |
| `unrecognizedNodeProcesses` | {'int': 2812} |
| `unrecognizedNodePssKb` | {'int': 2812} |
| `unrecognizedOtherPssKb` | {'int': 2812} |
| `webBotAuthPssKb` | {'int': 2812} |
| `websockifyPssKb` | {'int': 2812} |
| `windowRouterPssKb` | {'int': 2812} |
| `x11vncPssKb` | {'int': 2812} |
| `xfcePanelPssKb` | {'int': 2812} |
| `xfwm4PssKb` | {'int': 2812} |
| `xvfbPssKb` | {'int': 2812} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 564} |
| `kind` | {'str': 564} |
| `source` | {'str': 564} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2812 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
