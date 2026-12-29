# sandbox_telemetry_parse — 2026-12-29 03:27:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=888928 lines=1274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 573 |
| `process_role_sample` | 573 |
| `store_fuse_start` | 120 |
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
| `chromeBrowserPssKb` | {'int': 573} |
| `chromeGpuPssKb` | {'int': 573} |
| `chromeOtherPssKb` | {'int': 573} |
| `chromeProcesses` | {'int': 573} |
| `chromeProfiles` | {'int': 573} |
| `chromeRendererMaxPssKb` | {'int': 573} |
| `chromeRendererPssKb` | {'int': 573} |
| `chromeRenderers` | {'int': 573} |
| `chromeTabs` | {'int': 573} |
| `chromeTabsProbedProfiles` | {'int': 573} |
| `chromeUtilityPssKb` | {'int': 573} |
| `desktopPssKb` | {'int': 573} |
| `hostPssKb` | {'int': 573} |
| `initMode` | {'str': 573} |
| `kind` | {'str': 573} |
| `memAvailableKb` | {'int': 573} |
| `memTotalKb` | {'int': 573} |
| `memoryTuning` | {'bool': 573} |
| `otherPssKb` | {'int': 573} |
| `processes` | {'int': 573} |
| `pssFallbackProcesses` | {'int': 573} |
| `pssShmemKb` | {'int': 573} |
| `shmemKb` | {'int': 573} |
| `systemdProcesses` | {'int': 573} |
| `systemdPssKb` | {'int': 573} |
| `tmpfsDevShmKb` | {'int': 573} |
| `tmpfsOtherKb` | {'int': 573} |
| `tmpfsRunKb` | {'int': 573} |
| `tmpfsRunUserKb` | {'int': 573} |
| `tmpfsTailnetKb` | {'int': 573} |
| `tmpfsTotalUsedKb` | {'int': 573} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 573} |
| `boundedLogPssKb` | {'int': 573} |
| `boxNodeOtherPssKb` | {'int': 573} |
| `boxSystemPssKb` | {'int': 573} |
| `cookiePersistPssKb` | {'int': 573} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 573} |
| `desktopOtherPssKb` | {'int': 573} |
| `egressTunnelPssKb` | {'int': 573} |
| `execDaemonPrimaryPssKb` | {'int': 573} |
| `execDaemonWindowProcesses` | {'int': 573} |
| `execDaemonWindowPssKb` | {'int': 573} |
| `exitWatchPssKb` | {'int': 573} |
| `kind` | {'str': 573} |
| `memoryTuning` | {'bool': 573} |
| `memoryWatchPssKb` | {'int': 573} |
| `picomPssKb` | {'int': 573} |
| `playwrightServerPssKb` | {'int': 573} |
| `playwrightWorkerPssKb` | {'int': 573} |
| `sandHostPssKb` | {'int': 573} |
| `sessionSyncPssKb` | {'int': 573} |
| `storeFusePssKb` | {'int': 573} |
| `supervisorPssKb` | {'int': 573} |
| `systemdJournaldPssKb` | {'int': 573} |
| `systemdOtherPssKb` | {'int': 573} |
| `trustAnchorsPssKb` | {'int': 573} |
| `uaGovernorPssKb` | {'int': 573} |
| `unrecognizedNodeProcesses` | {'int': 573} |
| `unrecognizedNodePssKb` | {'int': 573} |
| `unrecognizedOtherPssKb` | {'int': 573} |
| `webBotAuthPssKb` | {'int': 573} |
| `websockifyPssKb` | {'int': 573} |
| `windowRouterPssKb` | {'int': 573} |
| `x11vncPssKb` | {'int': 573} |
| `xfcePanelPssKb` | {'int': 573} |
| `xfwm4PssKb` | {'int': 573} |
| `xvfbPssKb` | {'int': 573} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 120} |
| `kind` | {'str': 120} |
| `source` | {'str': 120} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=573 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
