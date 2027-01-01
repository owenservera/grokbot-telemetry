# sandbox_telemetry_parse — 2027-01-01 06:31:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5802413 lines=8286
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3743 |
| `process_role_sample` | 3743 |
| `store_fuse_start` | 788 |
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
| `chromeBrowserPssKb` | {'int': 3743} |
| `chromeGpuPssKb` | {'int': 3743} |
| `chromeOtherPssKb` | {'int': 3743} |
| `chromeProcesses` | {'int': 3743} |
| `chromeProfiles` | {'int': 3743} |
| `chromeRendererMaxPssKb` | {'int': 3743} |
| `chromeRendererPssKb` | {'int': 3743} |
| `chromeRenderers` | {'int': 3743} |
| `chromeTabs` | {'int': 3743} |
| `chromeTabsProbedProfiles` | {'int': 3743} |
| `chromeUtilityPssKb` | {'int': 3743} |
| `desktopPssKb` | {'int': 3743} |
| `hostPssKb` | {'int': 3743} |
| `initMode` | {'str': 3743} |
| `kind` | {'str': 3743} |
| `memAvailableKb` | {'int': 3743} |
| `memTotalKb` | {'int': 3743} |
| `memoryTuning` | {'bool': 3743} |
| `otherPssKb` | {'int': 3743} |
| `processes` | {'int': 3743} |
| `pssFallbackProcesses` | {'int': 3743} |
| `pssShmemKb` | {'int': 3743} |
| `shmemKb` | {'int': 3743} |
| `systemdProcesses` | {'int': 3743} |
| `systemdPssKb` | {'int': 3743} |
| `tmpfsDevShmKb` | {'int': 3743} |
| `tmpfsOtherKb` | {'int': 3743} |
| `tmpfsRunKb` | {'int': 3743} |
| `tmpfsRunUserKb` | {'int': 3743} |
| `tmpfsTailnetKb` | {'int': 3743} |
| `tmpfsTotalUsedKb` | {'int': 3743} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3743} |
| `boundedLogPssKb` | {'int': 3743} |
| `boxNodeOtherPssKb` | {'int': 3743} |
| `boxSystemPssKb` | {'int': 3743} |
| `cookiePersistPssKb` | {'int': 3743} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3743} |
| `desktopOtherPssKb` | {'int': 3743} |
| `egressTunnelPssKb` | {'int': 3743} |
| `execDaemonPrimaryPssKb` | {'int': 3743} |
| `execDaemonWindowProcesses` | {'int': 3743} |
| `execDaemonWindowPssKb` | {'int': 3743} |
| `exitWatchPssKb` | {'int': 3743} |
| `kind` | {'str': 3743} |
| `memoryTuning` | {'bool': 3743} |
| `memoryWatchPssKb` | {'int': 3743} |
| `picomPssKb` | {'int': 3743} |
| `playwrightServerPssKb` | {'int': 3743} |
| `playwrightWorkerPssKb` | {'int': 3743} |
| `sandHostPssKb` | {'int': 3743} |
| `sessionSyncPssKb` | {'int': 3743} |
| `storeFusePssKb` | {'int': 3743} |
| `supervisorPssKb` | {'int': 3743} |
| `systemdJournaldPssKb` | {'int': 3743} |
| `systemdOtherPssKb` | {'int': 3743} |
| `trustAnchorsPssKb` | {'int': 3743} |
| `uaGovernorPssKb` | {'int': 3743} |
| `unrecognizedNodeProcesses` | {'int': 3743} |
| `unrecognizedNodePssKb` | {'int': 3743} |
| `unrecognizedOtherPssKb` | {'int': 3743} |
| `webBotAuthPssKb` | {'int': 3743} |
| `websockifyPssKb` | {'int': 3743} |
| `windowRouterPssKb` | {'int': 3743} |
| `x11vncPssKb` | {'int': 3743} |
| `xfcePanelPssKb` | {'int': 3743} |
| `xfwm4PssKb` | {'int': 3743} |
| `xvfbPssKb` | {'int': 3743} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 788} |
| `kind` | {'str': 788} |
| `source` | {'str': 788} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3743 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
