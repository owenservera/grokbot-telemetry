# sandbox_telemetry_parse — 2027-01-01 15:09:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6347096 lines=9071
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4094 |
| `process_role_sample` | 4094 |
| `store_fuse_start` | 871 |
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
| `chromeBrowserPssKb` | {'int': 4094} |
| `chromeGpuPssKb` | {'int': 4094} |
| `chromeOtherPssKb` | {'int': 4094} |
| `chromeProcesses` | {'int': 4094} |
| `chromeProfiles` | {'int': 4094} |
| `chromeRendererMaxPssKb` | {'int': 4094} |
| `chromeRendererPssKb` | {'int': 4094} |
| `chromeRenderers` | {'int': 4094} |
| `chromeTabs` | {'int': 4094} |
| `chromeTabsProbedProfiles` | {'int': 4094} |
| `chromeUtilityPssKb` | {'int': 4094} |
| `desktopPssKb` | {'int': 4094} |
| `hostPssKb` | {'int': 4094} |
| `initMode` | {'str': 4094} |
| `kind` | {'str': 4094} |
| `memAvailableKb` | {'int': 4094} |
| `memTotalKb` | {'int': 4094} |
| `memoryTuning` | {'bool': 4094} |
| `otherPssKb` | {'int': 4094} |
| `processes` | {'int': 4094} |
| `pssFallbackProcesses` | {'int': 4094} |
| `pssShmemKb` | {'int': 4094} |
| `shmemKb` | {'int': 4094} |
| `systemdProcesses` | {'int': 4094} |
| `systemdPssKb` | {'int': 4094} |
| `tmpfsDevShmKb` | {'int': 4094} |
| `tmpfsOtherKb` | {'int': 4094} |
| `tmpfsRunKb` | {'int': 4094} |
| `tmpfsRunUserKb` | {'int': 4094} |
| `tmpfsTailnetKb` | {'int': 4094} |
| `tmpfsTotalUsedKb` | {'int': 4094} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4094} |
| `boundedLogPssKb` | {'int': 4094} |
| `boxNodeOtherPssKb` | {'int': 4094} |
| `boxSystemPssKb` | {'int': 4094} |
| `cookiePersistPssKb` | {'int': 4094} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4094} |
| `desktopOtherPssKb` | {'int': 4094} |
| `egressTunnelPssKb` | {'int': 4094} |
| `execDaemonPrimaryPssKb` | {'int': 4094} |
| `execDaemonWindowProcesses` | {'int': 4094} |
| `execDaemonWindowPssKb` | {'int': 4094} |
| `exitWatchPssKb` | {'int': 4094} |
| `kind` | {'str': 4094} |
| `memoryTuning` | {'bool': 4094} |
| `memoryWatchPssKb` | {'int': 4094} |
| `picomPssKb` | {'int': 4094} |
| `playwrightServerPssKb` | {'int': 4094} |
| `playwrightWorkerPssKb` | {'int': 4094} |
| `sandHostPssKb` | {'int': 4094} |
| `sessionSyncPssKb` | {'int': 4094} |
| `storeFusePssKb` | {'int': 4094} |
| `supervisorPssKb` | {'int': 4094} |
| `systemdJournaldPssKb` | {'int': 4094} |
| `systemdOtherPssKb` | {'int': 4094} |
| `trustAnchorsPssKb` | {'int': 4094} |
| `uaGovernorPssKb` | {'int': 4094} |
| `unrecognizedNodeProcesses` | {'int': 4094} |
| `unrecognizedNodePssKb` | {'int': 4094} |
| `unrecognizedOtherPssKb` | {'int': 4094} |
| `webBotAuthPssKb` | {'int': 4094} |
| `websockifyPssKb` | {'int': 4094} |
| `windowRouterPssKb` | {'int': 4094} |
| `x11vncPssKb` | {'int': 4094} |
| `xfcePanelPssKb` | {'int': 4094} |
| `xfwm4PssKb` | {'int': 4094} |
| `xvfbPssKb` | {'int': 4094} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4094 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
