# sandbox_telemetry_parse — 2027-01-02 16:39:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8014837 lines=11446
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5170 |
| `process_role_sample` | 5170 |
| `store_fuse_start` | 1094 |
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
| `chromeBrowserPssKb` | {'int': 5170} |
| `chromeGpuPssKb` | {'int': 5170} |
| `chromeOtherPssKb` | {'int': 5170} |
| `chromeProcesses` | {'int': 5170} |
| `chromeProfiles` | {'int': 5170} |
| `chromeRendererMaxPssKb` | {'int': 5170} |
| `chromeRendererPssKb` | {'int': 5170} |
| `chromeRenderers` | {'int': 5170} |
| `chromeTabs` | {'int': 5170} |
| `chromeTabsProbedProfiles` | {'int': 5170} |
| `chromeUtilityPssKb` | {'int': 5170} |
| `desktopPssKb` | {'int': 5170} |
| `hostPssKb` | {'int': 5170} |
| `initMode` | {'str': 5170} |
| `kind` | {'str': 5170} |
| `memAvailableKb` | {'int': 5170} |
| `memTotalKb` | {'int': 5170} |
| `memoryTuning` | {'bool': 5170} |
| `otherPssKb` | {'int': 5170} |
| `processes` | {'int': 5170} |
| `pssFallbackProcesses` | {'int': 5170} |
| `pssShmemKb` | {'int': 5170} |
| `shmemKb` | {'int': 5170} |
| `systemdProcesses` | {'int': 5170} |
| `systemdPssKb` | {'int': 5170} |
| `tmpfsDevShmKb` | {'int': 5170} |
| `tmpfsOtherKb` | {'int': 5170} |
| `tmpfsRunKb` | {'int': 5170} |
| `tmpfsRunUserKb` | {'int': 5170} |
| `tmpfsTailnetKb` | {'int': 5170} |
| `tmpfsTotalUsedKb` | {'int': 5170} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5170} |
| `boundedLogPssKb` | {'int': 5170} |
| `boxNodeOtherPssKb` | {'int': 5170} |
| `boxSystemPssKb` | {'int': 5170} |
| `cookiePersistPssKb` | {'int': 5170} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5170} |
| `desktopOtherPssKb` | {'int': 5170} |
| `egressTunnelPssKb` | {'int': 5170} |
| `execDaemonPrimaryPssKb` | {'int': 5170} |
| `execDaemonWindowProcesses` | {'int': 5170} |
| `execDaemonWindowPssKb` | {'int': 5170} |
| `exitWatchPssKb` | {'int': 5170} |
| `kind` | {'str': 5170} |
| `memoryTuning` | {'bool': 5170} |
| `memoryWatchPssKb` | {'int': 5170} |
| `picomPssKb` | {'int': 5170} |
| `playwrightServerPssKb` | {'int': 5170} |
| `playwrightWorkerPssKb` | {'int': 5170} |
| `sandHostPssKb` | {'int': 5170} |
| `sessionSyncPssKb` | {'int': 5170} |
| `storeFusePssKb` | {'int': 5170} |
| `supervisorPssKb` | {'int': 5170} |
| `systemdJournaldPssKb` | {'int': 5170} |
| `systemdOtherPssKb` | {'int': 5170} |
| `trustAnchorsPssKb` | {'int': 5170} |
| `uaGovernorPssKb` | {'int': 5170} |
| `unrecognizedNodeProcesses` | {'int': 5170} |
| `unrecognizedNodePssKb` | {'int': 5170} |
| `unrecognizedOtherPssKb` | {'int': 5170} |
| `webBotAuthPssKb` | {'int': 5170} |
| `websockifyPssKb` | {'int': 5170} |
| `windowRouterPssKb` | {'int': 5170} |
| `x11vncPssKb` | {'int': 5170} |
| `xfcePanelPssKb` | {'int': 5170} |
| `xfwm4PssKb` | {'int': 5170} |
| `xvfbPssKb` | {'int': 5170} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5170 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
