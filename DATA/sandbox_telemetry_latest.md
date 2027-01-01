# sandbox_telemetry_parse — 2027-01-01 16:43:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6464408 lines=9232
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4170 |
| `process_role_sample` | 4170 |
| `store_fuse_start` | 880 |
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
| `chromeBrowserPssKb` | {'int': 4170} |
| `chromeGpuPssKb` | {'int': 4170} |
| `chromeOtherPssKb` | {'int': 4170} |
| `chromeProcesses` | {'int': 4170} |
| `chromeProfiles` | {'int': 4170} |
| `chromeRendererMaxPssKb` | {'int': 4170} |
| `chromeRendererPssKb` | {'int': 4170} |
| `chromeRenderers` | {'int': 4170} |
| `chromeTabs` | {'int': 4170} |
| `chromeTabsProbedProfiles` | {'int': 4170} |
| `chromeUtilityPssKb` | {'int': 4170} |
| `desktopPssKb` | {'int': 4170} |
| `hostPssKb` | {'int': 4170} |
| `initMode` | {'str': 4170} |
| `kind` | {'str': 4170} |
| `memAvailableKb` | {'int': 4170} |
| `memTotalKb` | {'int': 4170} |
| `memoryTuning` | {'bool': 4170} |
| `otherPssKb` | {'int': 4170} |
| `processes` | {'int': 4170} |
| `pssFallbackProcesses` | {'int': 4170} |
| `pssShmemKb` | {'int': 4170} |
| `shmemKb` | {'int': 4170} |
| `systemdProcesses` | {'int': 4170} |
| `systemdPssKb` | {'int': 4170} |
| `tmpfsDevShmKb` | {'int': 4170} |
| `tmpfsOtherKb` | {'int': 4170} |
| `tmpfsRunKb` | {'int': 4170} |
| `tmpfsRunUserKb` | {'int': 4170} |
| `tmpfsTailnetKb` | {'int': 4170} |
| `tmpfsTotalUsedKb` | {'int': 4170} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4170} |
| `boundedLogPssKb` | {'int': 4170} |
| `boxNodeOtherPssKb` | {'int': 4170} |
| `boxSystemPssKb` | {'int': 4170} |
| `cookiePersistPssKb` | {'int': 4170} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4170} |
| `desktopOtherPssKb` | {'int': 4170} |
| `egressTunnelPssKb` | {'int': 4170} |
| `execDaemonPrimaryPssKb` | {'int': 4170} |
| `execDaemonWindowProcesses` | {'int': 4170} |
| `execDaemonWindowPssKb` | {'int': 4170} |
| `exitWatchPssKb` | {'int': 4170} |
| `kind` | {'str': 4170} |
| `memoryTuning` | {'bool': 4170} |
| `memoryWatchPssKb` | {'int': 4170} |
| `picomPssKb` | {'int': 4170} |
| `playwrightServerPssKb` | {'int': 4170} |
| `playwrightWorkerPssKb` | {'int': 4170} |
| `sandHostPssKb` | {'int': 4170} |
| `sessionSyncPssKb` | {'int': 4170} |
| `storeFusePssKb` | {'int': 4170} |
| `supervisorPssKb` | {'int': 4170} |
| `systemdJournaldPssKb` | {'int': 4170} |
| `systemdOtherPssKb` | {'int': 4170} |
| `trustAnchorsPssKb` | {'int': 4170} |
| `uaGovernorPssKb` | {'int': 4170} |
| `unrecognizedNodeProcesses` | {'int': 4170} |
| `unrecognizedNodePssKb` | {'int': 4170} |
| `unrecognizedOtherPssKb` | {'int': 4170} |
| `webBotAuthPssKb` | {'int': 4170} |
| `websockifyPssKb` | {'int': 4170} |
| `windowRouterPssKb` | {'int': 4170} |
| `x11vncPssKb` | {'int': 4170} |
| `xfcePanelPssKb` | {'int': 4170} |
| `xfwm4PssKb` | {'int': 4170} |
| `xvfbPssKb` | {'int': 4170} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 880} |
| `kind` | {'str': 880} |
| `source` | {'str': 880} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4170 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
