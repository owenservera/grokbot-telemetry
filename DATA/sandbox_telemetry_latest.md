# sandbox_telemetry_parse — 2027-01-01 11:53:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6143839 lines=8778
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3963 |
| `process_role_sample` | 3963 |
| `store_fuse_start` | 840 |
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
| `chromeBrowserPssKb` | {'int': 3963} |
| `chromeGpuPssKb` | {'int': 3963} |
| `chromeOtherPssKb` | {'int': 3963} |
| `chromeProcesses` | {'int': 3963} |
| `chromeProfiles` | {'int': 3963} |
| `chromeRendererMaxPssKb` | {'int': 3963} |
| `chromeRendererPssKb` | {'int': 3963} |
| `chromeRenderers` | {'int': 3963} |
| `chromeTabs` | {'int': 3963} |
| `chromeTabsProbedProfiles` | {'int': 3963} |
| `chromeUtilityPssKb` | {'int': 3963} |
| `desktopPssKb` | {'int': 3963} |
| `hostPssKb` | {'int': 3963} |
| `initMode` | {'str': 3963} |
| `kind` | {'str': 3963} |
| `memAvailableKb` | {'int': 3963} |
| `memTotalKb` | {'int': 3963} |
| `memoryTuning` | {'bool': 3963} |
| `otherPssKb` | {'int': 3963} |
| `processes` | {'int': 3963} |
| `pssFallbackProcesses` | {'int': 3963} |
| `pssShmemKb` | {'int': 3963} |
| `shmemKb` | {'int': 3963} |
| `systemdProcesses` | {'int': 3963} |
| `systemdPssKb` | {'int': 3963} |
| `tmpfsDevShmKb` | {'int': 3963} |
| `tmpfsOtherKb` | {'int': 3963} |
| `tmpfsRunKb` | {'int': 3963} |
| `tmpfsRunUserKb` | {'int': 3963} |
| `tmpfsTailnetKb` | {'int': 3963} |
| `tmpfsTotalUsedKb` | {'int': 3963} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3963} |
| `boundedLogPssKb` | {'int': 3963} |
| `boxNodeOtherPssKb` | {'int': 3963} |
| `boxSystemPssKb` | {'int': 3963} |
| `cookiePersistPssKb` | {'int': 3963} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3963} |
| `desktopOtherPssKb` | {'int': 3963} |
| `egressTunnelPssKb` | {'int': 3963} |
| `execDaemonPrimaryPssKb` | {'int': 3963} |
| `execDaemonWindowProcesses` | {'int': 3963} |
| `execDaemonWindowPssKb` | {'int': 3963} |
| `exitWatchPssKb` | {'int': 3963} |
| `kind` | {'str': 3963} |
| `memoryTuning` | {'bool': 3963} |
| `memoryWatchPssKb` | {'int': 3963} |
| `picomPssKb` | {'int': 3963} |
| `playwrightServerPssKb` | {'int': 3963} |
| `playwrightWorkerPssKb` | {'int': 3963} |
| `sandHostPssKb` | {'int': 3963} |
| `sessionSyncPssKb` | {'int': 3963} |
| `storeFusePssKb` | {'int': 3963} |
| `supervisorPssKb` | {'int': 3963} |
| `systemdJournaldPssKb` | {'int': 3963} |
| `systemdOtherPssKb` | {'int': 3963} |
| `trustAnchorsPssKb` | {'int': 3963} |
| `uaGovernorPssKb` | {'int': 3963} |
| `unrecognizedNodeProcesses` | {'int': 3963} |
| `unrecognizedNodePssKb` | {'int': 3963} |
| `unrecognizedOtherPssKb` | {'int': 3963} |
| `webBotAuthPssKb` | {'int': 3963} |
| `websockifyPssKb` | {'int': 3963} |
| `windowRouterPssKb` | {'int': 3963} |
| `x11vncPssKb` | {'int': 3963} |
| `xfcePanelPssKb` | {'int': 3963} |
| `xfwm4PssKb` | {'int': 3963} |
| `xvfbPssKb` | {'int': 3963} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 840} |
| `kind` | {'str': 840} |
| `source` | {'str': 840} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3963 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
