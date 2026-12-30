# sandbox_telemetry_parse — 2026-12-30 17:32:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3426867 lines=4867
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2212 |
| `process_role_sample` | 2212 |
| `store_fuse_start` | 435 |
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
| `chromeBrowserPssKb` | {'int': 2212} |
| `chromeGpuPssKb` | {'int': 2212} |
| `chromeOtherPssKb` | {'int': 2212} |
| `chromeProcesses` | {'int': 2212} |
| `chromeProfiles` | {'int': 2212} |
| `chromeRendererMaxPssKb` | {'int': 2212} |
| `chromeRendererPssKb` | {'int': 2212} |
| `chromeRenderers` | {'int': 2212} |
| `chromeTabs` | {'int': 2212} |
| `chromeTabsProbedProfiles` | {'int': 2212} |
| `chromeUtilityPssKb` | {'int': 2212} |
| `desktopPssKb` | {'int': 2212} |
| `hostPssKb` | {'int': 2212} |
| `initMode` | {'str': 2212} |
| `kind` | {'str': 2212} |
| `memAvailableKb` | {'int': 2212} |
| `memTotalKb` | {'int': 2212} |
| `memoryTuning` | {'bool': 2212} |
| `otherPssKb` | {'int': 2212} |
| `processes` | {'int': 2212} |
| `pssFallbackProcesses` | {'int': 2212} |
| `pssShmemKb` | {'int': 2212} |
| `shmemKb` | {'int': 2212} |
| `systemdProcesses` | {'int': 2212} |
| `systemdPssKb` | {'int': 2212} |
| `tmpfsDevShmKb` | {'int': 2212} |
| `tmpfsOtherKb` | {'int': 2212} |
| `tmpfsRunKb` | {'int': 2212} |
| `tmpfsRunUserKb` | {'int': 2212} |
| `tmpfsTailnetKb` | {'int': 2212} |
| `tmpfsTotalUsedKb` | {'int': 2212} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2212} |
| `boundedLogPssKb` | {'int': 2212} |
| `boxNodeOtherPssKb` | {'int': 2212} |
| `boxSystemPssKb` | {'int': 2212} |
| `cookiePersistPssKb` | {'int': 2212} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2212} |
| `desktopOtherPssKb` | {'int': 2212} |
| `egressTunnelPssKb` | {'int': 2212} |
| `execDaemonPrimaryPssKb` | {'int': 2212} |
| `execDaemonWindowProcesses` | {'int': 2212} |
| `execDaemonWindowPssKb` | {'int': 2212} |
| `exitWatchPssKb` | {'int': 2212} |
| `kind` | {'str': 2212} |
| `memoryTuning` | {'bool': 2212} |
| `memoryWatchPssKb` | {'int': 2212} |
| `picomPssKb` | {'int': 2212} |
| `playwrightServerPssKb` | {'int': 2212} |
| `playwrightWorkerPssKb` | {'int': 2212} |
| `sandHostPssKb` | {'int': 2212} |
| `sessionSyncPssKb` | {'int': 2212} |
| `storeFusePssKb` | {'int': 2212} |
| `supervisorPssKb` | {'int': 2212} |
| `systemdJournaldPssKb` | {'int': 2212} |
| `systemdOtherPssKb` | {'int': 2212} |
| `trustAnchorsPssKb` | {'int': 2212} |
| `uaGovernorPssKb` | {'int': 2212} |
| `unrecognizedNodeProcesses` | {'int': 2212} |
| `unrecognizedNodePssKb` | {'int': 2212} |
| `unrecognizedOtherPssKb` | {'int': 2212} |
| `webBotAuthPssKb` | {'int': 2212} |
| `websockifyPssKb` | {'int': 2212} |
| `windowRouterPssKb` | {'int': 2212} |
| `x11vncPssKb` | {'int': 2212} |
| `xfcePanelPssKb` | {'int': 2212} |
| `xfwm4PssKb` | {'int': 2212} |
| `xvfbPssKb` | {'int': 2212} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 435} |
| `kind` | {'str': 435} |
| `source` | {'str': 435} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2212 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
