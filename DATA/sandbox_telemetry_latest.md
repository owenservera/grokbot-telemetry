# sandbox_telemetry_parse — 2027-01-02 00:30:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6939541 lines=9920
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4476 |
| `process_role_sample` | 4476 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4476} |
| `chromeGpuPssKb` | {'int': 4476} |
| `chromeOtherPssKb` | {'int': 4476} |
| `chromeProcesses` | {'int': 4476} |
| `chromeProfiles` | {'int': 4476} |
| `chromeRendererMaxPssKb` | {'int': 4476} |
| `chromeRendererPssKb` | {'int': 4476} |
| `chromeRenderers` | {'int': 4476} |
| `chromeTabs` | {'int': 4476} |
| `chromeTabsProbedProfiles` | {'int': 4476} |
| `chromeUtilityPssKb` | {'int': 4476} |
| `desktopPssKb` | {'int': 4476} |
| `hostPssKb` | {'int': 4476} |
| `initMode` | {'str': 4476} |
| `kind` | {'str': 4476} |
| `memAvailableKb` | {'int': 4476} |
| `memTotalKb` | {'int': 4476} |
| `memoryTuning` | {'bool': 4476} |
| `otherPssKb` | {'int': 4476} |
| `processes` | {'int': 4476} |
| `pssFallbackProcesses` | {'int': 4476} |
| `pssShmemKb` | {'int': 4476} |
| `shmemKb` | {'int': 4476} |
| `systemdProcesses` | {'int': 4476} |
| `systemdPssKb` | {'int': 4476} |
| `tmpfsDevShmKb` | {'int': 4476} |
| `tmpfsOtherKb` | {'int': 4476} |
| `tmpfsRunKb` | {'int': 4476} |
| `tmpfsRunUserKb` | {'int': 4476} |
| `tmpfsTailnetKb` | {'int': 4476} |
| `tmpfsTotalUsedKb` | {'int': 4476} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4476} |
| `boundedLogPssKb` | {'int': 4476} |
| `boxNodeOtherPssKb` | {'int': 4476} |
| `boxSystemPssKb` | {'int': 4476} |
| `cookiePersistPssKb` | {'int': 4476} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4476} |
| `desktopOtherPssKb` | {'int': 4476} |
| `egressTunnelPssKb` | {'int': 4476} |
| `execDaemonPrimaryPssKb` | {'int': 4476} |
| `execDaemonWindowProcesses` | {'int': 4476} |
| `execDaemonWindowPssKb` | {'int': 4476} |
| `exitWatchPssKb` | {'int': 4476} |
| `kind` | {'str': 4476} |
| `memoryTuning` | {'bool': 4476} |
| `memoryWatchPssKb` | {'int': 4476} |
| `picomPssKb` | {'int': 4476} |
| `playwrightServerPssKb` | {'int': 4476} |
| `playwrightWorkerPssKb` | {'int': 4476} |
| `sandHostPssKb` | {'int': 4476} |
| `sessionSyncPssKb` | {'int': 4476} |
| `storeFusePssKb` | {'int': 4476} |
| `supervisorPssKb` | {'int': 4476} |
| `systemdJournaldPssKb` | {'int': 4476} |
| `systemdOtherPssKb` | {'int': 4476} |
| `trustAnchorsPssKb` | {'int': 4476} |
| `uaGovernorPssKb` | {'int': 4476} |
| `unrecognizedNodeProcesses` | {'int': 4476} |
| `unrecognizedNodePssKb` | {'int': 4476} |
| `unrecognizedOtherPssKb` | {'int': 4476} |
| `webBotAuthPssKb` | {'int': 4476} |
| `websockifyPssKb` | {'int': 4476} |
| `windowRouterPssKb` | {'int': 4476} |
| `x11vncPssKb` | {'int': 4476} |
| `xfcePanelPssKb` | {'int': 4476} |
| `xfwm4PssKb` | {'int': 4476} |
| `xvfbPssKb` | {'int': 4476} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4476 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
