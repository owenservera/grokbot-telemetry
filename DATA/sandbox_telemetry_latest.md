# sandbox_telemetry_parse — 2027-01-01 10:04:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6025901 lines=8608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3887 |
| `process_role_sample` | 3887 |
| `store_fuse_start` | 822 |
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
| `chromeBrowserPssKb` | {'int': 3887} |
| `chromeGpuPssKb` | {'int': 3887} |
| `chromeOtherPssKb` | {'int': 3887} |
| `chromeProcesses` | {'int': 3887} |
| `chromeProfiles` | {'int': 3887} |
| `chromeRendererMaxPssKb` | {'int': 3887} |
| `chromeRendererPssKb` | {'int': 3887} |
| `chromeRenderers` | {'int': 3887} |
| `chromeTabs` | {'int': 3887} |
| `chromeTabsProbedProfiles` | {'int': 3887} |
| `chromeUtilityPssKb` | {'int': 3887} |
| `desktopPssKb` | {'int': 3887} |
| `hostPssKb` | {'int': 3887} |
| `initMode` | {'str': 3887} |
| `kind` | {'str': 3887} |
| `memAvailableKb` | {'int': 3887} |
| `memTotalKb` | {'int': 3887} |
| `memoryTuning` | {'bool': 3887} |
| `otherPssKb` | {'int': 3887} |
| `processes` | {'int': 3887} |
| `pssFallbackProcesses` | {'int': 3887} |
| `pssShmemKb` | {'int': 3887} |
| `shmemKb` | {'int': 3887} |
| `systemdProcesses` | {'int': 3887} |
| `systemdPssKb` | {'int': 3887} |
| `tmpfsDevShmKb` | {'int': 3887} |
| `tmpfsOtherKb` | {'int': 3887} |
| `tmpfsRunKb` | {'int': 3887} |
| `tmpfsRunUserKb` | {'int': 3887} |
| `tmpfsTailnetKb` | {'int': 3887} |
| `tmpfsTotalUsedKb` | {'int': 3887} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3887} |
| `boundedLogPssKb` | {'int': 3887} |
| `boxNodeOtherPssKb` | {'int': 3887} |
| `boxSystemPssKb` | {'int': 3887} |
| `cookiePersistPssKb` | {'int': 3887} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3887} |
| `desktopOtherPssKb` | {'int': 3887} |
| `egressTunnelPssKb` | {'int': 3887} |
| `execDaemonPrimaryPssKb` | {'int': 3887} |
| `execDaemonWindowProcesses` | {'int': 3887} |
| `execDaemonWindowPssKb` | {'int': 3887} |
| `exitWatchPssKb` | {'int': 3887} |
| `kind` | {'str': 3887} |
| `memoryTuning` | {'bool': 3887} |
| `memoryWatchPssKb` | {'int': 3887} |
| `picomPssKb` | {'int': 3887} |
| `playwrightServerPssKb` | {'int': 3887} |
| `playwrightWorkerPssKb` | {'int': 3887} |
| `sandHostPssKb` | {'int': 3887} |
| `sessionSyncPssKb` | {'int': 3887} |
| `storeFusePssKb` | {'int': 3887} |
| `supervisorPssKb` | {'int': 3887} |
| `systemdJournaldPssKb` | {'int': 3887} |
| `systemdOtherPssKb` | {'int': 3887} |
| `trustAnchorsPssKb` | {'int': 3887} |
| `uaGovernorPssKb` | {'int': 3887} |
| `unrecognizedNodeProcesses` | {'int': 3887} |
| `unrecognizedNodePssKb` | {'int': 3887} |
| `unrecognizedOtherPssKb` | {'int': 3887} |
| `webBotAuthPssKb` | {'int': 3887} |
| `websockifyPssKb` | {'int': 3887} |
| `windowRouterPssKb` | {'int': 3887} |
| `x11vncPssKb` | {'int': 3887} |
| `xfcePanelPssKb` | {'int': 3887} |
| `xfwm4PssKb` | {'int': 3887} |
| `xvfbPssKb` | {'int': 3887} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 822} |
| `kind` | {'str': 822} |
| `source` | {'str': 822} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3887 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
