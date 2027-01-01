# sandbox_telemetry_parse — 2027-01-01 06:11:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5779031 lines=8251
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3728 |
| `process_role_sample` | 3728 |
| `store_fuse_start` | 783 |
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
| `chromeBrowserPssKb` | {'int': 3728} |
| `chromeGpuPssKb` | {'int': 3728} |
| `chromeOtherPssKb` | {'int': 3728} |
| `chromeProcesses` | {'int': 3728} |
| `chromeProfiles` | {'int': 3728} |
| `chromeRendererMaxPssKb` | {'int': 3728} |
| `chromeRendererPssKb` | {'int': 3728} |
| `chromeRenderers` | {'int': 3728} |
| `chromeTabs` | {'int': 3728} |
| `chromeTabsProbedProfiles` | {'int': 3728} |
| `chromeUtilityPssKb` | {'int': 3728} |
| `desktopPssKb` | {'int': 3728} |
| `hostPssKb` | {'int': 3728} |
| `initMode` | {'str': 3728} |
| `kind` | {'str': 3728} |
| `memAvailableKb` | {'int': 3728} |
| `memTotalKb` | {'int': 3728} |
| `memoryTuning` | {'bool': 3728} |
| `otherPssKb` | {'int': 3728} |
| `processes` | {'int': 3728} |
| `pssFallbackProcesses` | {'int': 3728} |
| `pssShmemKb` | {'int': 3728} |
| `shmemKb` | {'int': 3728} |
| `systemdProcesses` | {'int': 3728} |
| `systemdPssKb` | {'int': 3728} |
| `tmpfsDevShmKb` | {'int': 3728} |
| `tmpfsOtherKb` | {'int': 3728} |
| `tmpfsRunKb` | {'int': 3728} |
| `tmpfsRunUserKb` | {'int': 3728} |
| `tmpfsTailnetKb` | {'int': 3728} |
| `tmpfsTotalUsedKb` | {'int': 3728} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3728} |
| `boundedLogPssKb` | {'int': 3728} |
| `boxNodeOtherPssKb` | {'int': 3728} |
| `boxSystemPssKb` | {'int': 3728} |
| `cookiePersistPssKb` | {'int': 3728} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3728} |
| `desktopOtherPssKb` | {'int': 3728} |
| `egressTunnelPssKb` | {'int': 3728} |
| `execDaemonPrimaryPssKb` | {'int': 3728} |
| `execDaemonWindowProcesses` | {'int': 3728} |
| `execDaemonWindowPssKb` | {'int': 3728} |
| `exitWatchPssKb` | {'int': 3728} |
| `kind` | {'str': 3728} |
| `memoryTuning` | {'bool': 3728} |
| `memoryWatchPssKb` | {'int': 3728} |
| `picomPssKb` | {'int': 3728} |
| `playwrightServerPssKb` | {'int': 3728} |
| `playwrightWorkerPssKb` | {'int': 3728} |
| `sandHostPssKb` | {'int': 3728} |
| `sessionSyncPssKb` | {'int': 3728} |
| `storeFusePssKb` | {'int': 3728} |
| `supervisorPssKb` | {'int': 3728} |
| `systemdJournaldPssKb` | {'int': 3728} |
| `systemdOtherPssKb` | {'int': 3728} |
| `trustAnchorsPssKb` | {'int': 3728} |
| `uaGovernorPssKb` | {'int': 3728} |
| `unrecognizedNodeProcesses` | {'int': 3728} |
| `unrecognizedNodePssKb` | {'int': 3728} |
| `unrecognizedOtherPssKb` | {'int': 3728} |
| `webBotAuthPssKb` | {'int': 3728} |
| `websockifyPssKb` | {'int': 3728} |
| `windowRouterPssKb` | {'int': 3728} |
| `x11vncPssKb` | {'int': 3728} |
| `xfcePanelPssKb` | {'int': 3728} |
| `xfwm4PssKb` | {'int': 3728} |
| `xvfbPssKb` | {'int': 3728} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 783} |
| `kind` | {'str': 783} |
| `source` | {'str': 783} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3728 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
