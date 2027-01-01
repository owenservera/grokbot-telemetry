# sandbox_telemetry_parse — 2027-01-02 00:28:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6936471 lines=9916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4474 |
| `process_role_sample` | 4474 |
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
| `chromeBrowserPssKb` | {'int': 4474} |
| `chromeGpuPssKb` | {'int': 4474} |
| `chromeOtherPssKb` | {'int': 4474} |
| `chromeProcesses` | {'int': 4474} |
| `chromeProfiles` | {'int': 4474} |
| `chromeRendererMaxPssKb` | {'int': 4474} |
| `chromeRendererPssKb` | {'int': 4474} |
| `chromeRenderers` | {'int': 4474} |
| `chromeTabs` | {'int': 4474} |
| `chromeTabsProbedProfiles` | {'int': 4474} |
| `chromeUtilityPssKb` | {'int': 4474} |
| `desktopPssKb` | {'int': 4474} |
| `hostPssKb` | {'int': 4474} |
| `initMode` | {'str': 4474} |
| `kind` | {'str': 4474} |
| `memAvailableKb` | {'int': 4474} |
| `memTotalKb` | {'int': 4474} |
| `memoryTuning` | {'bool': 4474} |
| `otherPssKb` | {'int': 4474} |
| `processes` | {'int': 4474} |
| `pssFallbackProcesses` | {'int': 4474} |
| `pssShmemKb` | {'int': 4474} |
| `shmemKb` | {'int': 4474} |
| `systemdProcesses` | {'int': 4474} |
| `systemdPssKb` | {'int': 4474} |
| `tmpfsDevShmKb` | {'int': 4474} |
| `tmpfsOtherKb` | {'int': 4474} |
| `tmpfsRunKb` | {'int': 4474} |
| `tmpfsRunUserKb` | {'int': 4474} |
| `tmpfsTailnetKb` | {'int': 4474} |
| `tmpfsTotalUsedKb` | {'int': 4474} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4474} |
| `boundedLogPssKb` | {'int': 4474} |
| `boxNodeOtherPssKb` | {'int': 4474} |
| `boxSystemPssKb` | {'int': 4474} |
| `cookiePersistPssKb` | {'int': 4474} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4474} |
| `desktopOtherPssKb` | {'int': 4474} |
| `egressTunnelPssKb` | {'int': 4474} |
| `execDaemonPrimaryPssKb` | {'int': 4474} |
| `execDaemonWindowProcesses` | {'int': 4474} |
| `execDaemonWindowPssKb` | {'int': 4474} |
| `exitWatchPssKb` | {'int': 4474} |
| `kind` | {'str': 4474} |
| `memoryTuning` | {'bool': 4474} |
| `memoryWatchPssKb` | {'int': 4474} |
| `picomPssKb` | {'int': 4474} |
| `playwrightServerPssKb` | {'int': 4474} |
| `playwrightWorkerPssKb` | {'int': 4474} |
| `sandHostPssKb` | {'int': 4474} |
| `sessionSyncPssKb` | {'int': 4474} |
| `storeFusePssKb` | {'int': 4474} |
| `supervisorPssKb` | {'int': 4474} |
| `systemdJournaldPssKb` | {'int': 4474} |
| `systemdOtherPssKb` | {'int': 4474} |
| `trustAnchorsPssKb` | {'int': 4474} |
| `uaGovernorPssKb` | {'int': 4474} |
| `unrecognizedNodeProcesses` | {'int': 4474} |
| `unrecognizedNodePssKb` | {'int': 4474} |
| `unrecognizedOtherPssKb` | {'int': 4474} |
| `webBotAuthPssKb` | {'int': 4474} |
| `websockifyPssKb` | {'int': 4474} |
| `windowRouterPssKb` | {'int': 4474} |
| `x11vncPssKb` | {'int': 4474} |
| `xfcePanelPssKb` | {'int': 4474} |
| `xfwm4PssKb` | {'int': 4474} |
| `xvfbPssKb` | {'int': 4474} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4474 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
