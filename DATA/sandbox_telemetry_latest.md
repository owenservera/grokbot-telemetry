# sandbox_telemetry_parse — 2027-01-01 13:09:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6219882 lines=8888
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4012 |
| `process_role_sample` | 4012 |
| `store_fuse_start` | 852 |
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
| `chromeBrowserPssKb` | {'int': 4012} |
| `chromeGpuPssKb` | {'int': 4012} |
| `chromeOtherPssKb` | {'int': 4012} |
| `chromeProcesses` | {'int': 4012} |
| `chromeProfiles` | {'int': 4012} |
| `chromeRendererMaxPssKb` | {'int': 4012} |
| `chromeRendererPssKb` | {'int': 4012} |
| `chromeRenderers` | {'int': 4012} |
| `chromeTabs` | {'int': 4012} |
| `chromeTabsProbedProfiles` | {'int': 4012} |
| `chromeUtilityPssKb` | {'int': 4012} |
| `desktopPssKb` | {'int': 4012} |
| `hostPssKb` | {'int': 4012} |
| `initMode` | {'str': 4012} |
| `kind` | {'str': 4012} |
| `memAvailableKb` | {'int': 4012} |
| `memTotalKb` | {'int': 4012} |
| `memoryTuning` | {'bool': 4012} |
| `otherPssKb` | {'int': 4012} |
| `processes` | {'int': 4012} |
| `pssFallbackProcesses` | {'int': 4012} |
| `pssShmemKb` | {'int': 4012} |
| `shmemKb` | {'int': 4012} |
| `systemdProcesses` | {'int': 4012} |
| `systemdPssKb` | {'int': 4012} |
| `tmpfsDevShmKb` | {'int': 4012} |
| `tmpfsOtherKb` | {'int': 4012} |
| `tmpfsRunKb` | {'int': 4012} |
| `tmpfsRunUserKb` | {'int': 4012} |
| `tmpfsTailnetKb` | {'int': 4012} |
| `tmpfsTotalUsedKb` | {'int': 4012} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4012} |
| `boundedLogPssKb` | {'int': 4012} |
| `boxNodeOtherPssKb` | {'int': 4012} |
| `boxSystemPssKb` | {'int': 4012} |
| `cookiePersistPssKb` | {'int': 4012} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4012} |
| `desktopOtherPssKb` | {'int': 4012} |
| `egressTunnelPssKb` | {'int': 4012} |
| `execDaemonPrimaryPssKb` | {'int': 4012} |
| `execDaemonWindowProcesses` | {'int': 4012} |
| `execDaemonWindowPssKb` | {'int': 4012} |
| `exitWatchPssKb` | {'int': 4012} |
| `kind` | {'str': 4012} |
| `memoryTuning` | {'bool': 4012} |
| `memoryWatchPssKb` | {'int': 4012} |
| `picomPssKb` | {'int': 4012} |
| `playwrightServerPssKb` | {'int': 4012} |
| `playwrightWorkerPssKb` | {'int': 4012} |
| `sandHostPssKb` | {'int': 4012} |
| `sessionSyncPssKb` | {'int': 4012} |
| `storeFusePssKb` | {'int': 4012} |
| `supervisorPssKb` | {'int': 4012} |
| `systemdJournaldPssKb` | {'int': 4012} |
| `systemdOtherPssKb` | {'int': 4012} |
| `trustAnchorsPssKb` | {'int': 4012} |
| `uaGovernorPssKb` | {'int': 4012} |
| `unrecognizedNodeProcesses` | {'int': 4012} |
| `unrecognizedNodePssKb` | {'int': 4012} |
| `unrecognizedOtherPssKb` | {'int': 4012} |
| `webBotAuthPssKb` | {'int': 4012} |
| `websockifyPssKb` | {'int': 4012} |
| `windowRouterPssKb` | {'int': 4012} |
| `x11vncPssKb` | {'int': 4012} |
| `xfcePanelPssKb` | {'int': 4012} |
| `xfwm4PssKb` | {'int': 4012} |
| `xvfbPssKb` | {'int': 4012} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 852} |
| `kind` | {'str': 852} |
| `source` | {'str': 852} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4012 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
