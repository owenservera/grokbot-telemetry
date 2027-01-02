# sandbox_telemetry_parse — 2027-01-02 13:03:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7776343 lines=11110
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5016 |
| `process_role_sample` | 5016 |
| `store_fuse_start` | 1066 |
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
| `chromeBrowserPssKb` | {'int': 5016} |
| `chromeGpuPssKb` | {'int': 5016} |
| `chromeOtherPssKb` | {'int': 5016} |
| `chromeProcesses` | {'int': 5016} |
| `chromeProfiles` | {'int': 5016} |
| `chromeRendererMaxPssKb` | {'int': 5016} |
| `chromeRendererPssKb` | {'int': 5016} |
| `chromeRenderers` | {'int': 5016} |
| `chromeTabs` | {'int': 5016} |
| `chromeTabsProbedProfiles` | {'int': 5016} |
| `chromeUtilityPssKb` | {'int': 5016} |
| `desktopPssKb` | {'int': 5016} |
| `hostPssKb` | {'int': 5016} |
| `initMode` | {'str': 5016} |
| `kind` | {'str': 5016} |
| `memAvailableKb` | {'int': 5016} |
| `memTotalKb` | {'int': 5016} |
| `memoryTuning` | {'bool': 5016} |
| `otherPssKb` | {'int': 5016} |
| `processes` | {'int': 5016} |
| `pssFallbackProcesses` | {'int': 5016} |
| `pssShmemKb` | {'int': 5016} |
| `shmemKb` | {'int': 5016} |
| `systemdProcesses` | {'int': 5016} |
| `systemdPssKb` | {'int': 5016} |
| `tmpfsDevShmKb` | {'int': 5016} |
| `tmpfsOtherKb` | {'int': 5016} |
| `tmpfsRunKb` | {'int': 5016} |
| `tmpfsRunUserKb` | {'int': 5016} |
| `tmpfsTailnetKb` | {'int': 5016} |
| `tmpfsTotalUsedKb` | {'int': 5016} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5016} |
| `boundedLogPssKb` | {'int': 5016} |
| `boxNodeOtherPssKb` | {'int': 5016} |
| `boxSystemPssKb` | {'int': 5016} |
| `cookiePersistPssKb` | {'int': 5016} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5016} |
| `desktopOtherPssKb` | {'int': 5016} |
| `egressTunnelPssKb` | {'int': 5016} |
| `execDaemonPrimaryPssKb` | {'int': 5016} |
| `execDaemonWindowProcesses` | {'int': 5016} |
| `execDaemonWindowPssKb` | {'int': 5016} |
| `exitWatchPssKb` | {'int': 5016} |
| `kind` | {'str': 5016} |
| `memoryTuning` | {'bool': 5016} |
| `memoryWatchPssKb` | {'int': 5016} |
| `picomPssKb` | {'int': 5016} |
| `playwrightServerPssKb` | {'int': 5016} |
| `playwrightWorkerPssKb` | {'int': 5016} |
| `sandHostPssKb` | {'int': 5016} |
| `sessionSyncPssKb` | {'int': 5016} |
| `storeFusePssKb` | {'int': 5016} |
| `supervisorPssKb` | {'int': 5016} |
| `systemdJournaldPssKb` | {'int': 5016} |
| `systemdOtherPssKb` | {'int': 5016} |
| `trustAnchorsPssKb` | {'int': 5016} |
| `uaGovernorPssKb` | {'int': 5016} |
| `unrecognizedNodeProcesses` | {'int': 5016} |
| `unrecognizedNodePssKb` | {'int': 5016} |
| `unrecognizedOtherPssKb` | {'int': 5016} |
| `webBotAuthPssKb` | {'int': 5016} |
| `websockifyPssKb` | {'int': 5016} |
| `windowRouterPssKb` | {'int': 5016} |
| `x11vncPssKb` | {'int': 5016} |
| `xfcePanelPssKb` | {'int': 5016} |
| `xfwm4PssKb` | {'int': 5016} |
| `xvfbPssKb` | {'int': 5016} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1066} |
| `kind` | {'str': 1066} |
| `source` | {'str': 1066} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5016 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
