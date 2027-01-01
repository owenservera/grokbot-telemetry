# sandbox_telemetry_parse — 2027-01-01 23:01:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6852647 lines=9795
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4420 |
| `process_role_sample` | 4420 |
| `store_fuse_start` | 943 |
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
| `chromeBrowserPssKb` | {'int': 4420} |
| `chromeGpuPssKb` | {'int': 4420} |
| `chromeOtherPssKb` | {'int': 4420} |
| `chromeProcesses` | {'int': 4420} |
| `chromeProfiles` | {'int': 4420} |
| `chromeRendererMaxPssKb` | {'int': 4420} |
| `chromeRendererPssKb` | {'int': 4420} |
| `chromeRenderers` | {'int': 4420} |
| `chromeTabs` | {'int': 4420} |
| `chromeTabsProbedProfiles` | {'int': 4420} |
| `chromeUtilityPssKb` | {'int': 4420} |
| `desktopPssKb` | {'int': 4420} |
| `hostPssKb` | {'int': 4420} |
| `initMode` | {'str': 4420} |
| `kind` | {'str': 4420} |
| `memAvailableKb` | {'int': 4420} |
| `memTotalKb` | {'int': 4420} |
| `memoryTuning` | {'bool': 4420} |
| `otherPssKb` | {'int': 4420} |
| `processes` | {'int': 4420} |
| `pssFallbackProcesses` | {'int': 4420} |
| `pssShmemKb` | {'int': 4420} |
| `shmemKb` | {'int': 4420} |
| `systemdProcesses` | {'int': 4420} |
| `systemdPssKb` | {'int': 4420} |
| `tmpfsDevShmKb` | {'int': 4420} |
| `tmpfsOtherKb` | {'int': 4420} |
| `tmpfsRunKb` | {'int': 4420} |
| `tmpfsRunUserKb` | {'int': 4420} |
| `tmpfsTailnetKb` | {'int': 4420} |
| `tmpfsTotalUsedKb` | {'int': 4420} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4420} |
| `boundedLogPssKb` | {'int': 4420} |
| `boxNodeOtherPssKb` | {'int': 4420} |
| `boxSystemPssKb` | {'int': 4420} |
| `cookiePersistPssKb` | {'int': 4420} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4420} |
| `desktopOtherPssKb` | {'int': 4420} |
| `egressTunnelPssKb` | {'int': 4420} |
| `execDaemonPrimaryPssKb` | {'int': 4420} |
| `execDaemonWindowProcesses` | {'int': 4420} |
| `execDaemonWindowPssKb` | {'int': 4420} |
| `exitWatchPssKb` | {'int': 4420} |
| `kind` | {'str': 4420} |
| `memoryTuning` | {'bool': 4420} |
| `memoryWatchPssKb` | {'int': 4420} |
| `picomPssKb` | {'int': 4420} |
| `playwrightServerPssKb` | {'int': 4420} |
| `playwrightWorkerPssKb` | {'int': 4420} |
| `sandHostPssKb` | {'int': 4420} |
| `sessionSyncPssKb` | {'int': 4420} |
| `storeFusePssKb` | {'int': 4420} |
| `supervisorPssKb` | {'int': 4420} |
| `systemdJournaldPssKb` | {'int': 4420} |
| `systemdOtherPssKb` | {'int': 4420} |
| `trustAnchorsPssKb` | {'int': 4420} |
| `uaGovernorPssKb` | {'int': 4420} |
| `unrecognizedNodeProcesses` | {'int': 4420} |
| `unrecognizedNodePssKb` | {'int': 4420} |
| `unrecognizedOtherPssKb` | {'int': 4420} |
| `webBotAuthPssKb` | {'int': 4420} |
| `websockifyPssKb` | {'int': 4420} |
| `windowRouterPssKb` | {'int': 4420} |
| `x11vncPssKb` | {'int': 4420} |
| `xfcePanelPssKb` | {'int': 4420} |
| `xfwm4PssKb` | {'int': 4420} |
| `xvfbPssKb` | {'int': 4420} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 943} |
| `kind` | {'str': 943} |
| `source` | {'str': 943} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4420 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
