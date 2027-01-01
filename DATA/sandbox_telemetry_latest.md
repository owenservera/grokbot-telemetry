# sandbox_telemetry_parse — 2027-01-01 03:22:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5597282 lines=7987
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3611 |
| `process_role_sample` | 3611 |
| `store_fuse_start` | 753 |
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
| `chromeBrowserPssKb` | {'int': 3611} |
| `chromeGpuPssKb` | {'int': 3611} |
| `chromeOtherPssKb` | {'int': 3611} |
| `chromeProcesses` | {'int': 3611} |
| `chromeProfiles` | {'int': 3611} |
| `chromeRendererMaxPssKb` | {'int': 3611} |
| `chromeRendererPssKb` | {'int': 3611} |
| `chromeRenderers` | {'int': 3611} |
| `chromeTabs` | {'int': 3611} |
| `chromeTabsProbedProfiles` | {'int': 3611} |
| `chromeUtilityPssKb` | {'int': 3611} |
| `desktopPssKb` | {'int': 3611} |
| `hostPssKb` | {'int': 3611} |
| `initMode` | {'str': 3611} |
| `kind` | {'str': 3611} |
| `memAvailableKb` | {'int': 3611} |
| `memTotalKb` | {'int': 3611} |
| `memoryTuning` | {'bool': 3611} |
| `otherPssKb` | {'int': 3611} |
| `processes` | {'int': 3611} |
| `pssFallbackProcesses` | {'int': 3611} |
| `pssShmemKb` | {'int': 3611} |
| `shmemKb` | {'int': 3611} |
| `systemdProcesses` | {'int': 3611} |
| `systemdPssKb` | {'int': 3611} |
| `tmpfsDevShmKb` | {'int': 3611} |
| `tmpfsOtherKb` | {'int': 3611} |
| `tmpfsRunKb` | {'int': 3611} |
| `tmpfsRunUserKb` | {'int': 3611} |
| `tmpfsTailnetKb` | {'int': 3611} |
| `tmpfsTotalUsedKb` | {'int': 3611} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3611} |
| `boundedLogPssKb` | {'int': 3611} |
| `boxNodeOtherPssKb` | {'int': 3611} |
| `boxSystemPssKb` | {'int': 3611} |
| `cookiePersistPssKb` | {'int': 3611} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3611} |
| `desktopOtherPssKb` | {'int': 3611} |
| `egressTunnelPssKb` | {'int': 3611} |
| `execDaemonPrimaryPssKb` | {'int': 3611} |
| `execDaemonWindowProcesses` | {'int': 3611} |
| `execDaemonWindowPssKb` | {'int': 3611} |
| `exitWatchPssKb` | {'int': 3611} |
| `kind` | {'str': 3611} |
| `memoryTuning` | {'bool': 3611} |
| `memoryWatchPssKb` | {'int': 3611} |
| `picomPssKb` | {'int': 3611} |
| `playwrightServerPssKb` | {'int': 3611} |
| `playwrightWorkerPssKb` | {'int': 3611} |
| `sandHostPssKb` | {'int': 3611} |
| `sessionSyncPssKb` | {'int': 3611} |
| `storeFusePssKb` | {'int': 3611} |
| `supervisorPssKb` | {'int': 3611} |
| `systemdJournaldPssKb` | {'int': 3611} |
| `systemdOtherPssKb` | {'int': 3611} |
| `trustAnchorsPssKb` | {'int': 3611} |
| `uaGovernorPssKb` | {'int': 3611} |
| `unrecognizedNodeProcesses` | {'int': 3611} |
| `unrecognizedNodePssKb` | {'int': 3611} |
| `unrecognizedOtherPssKb` | {'int': 3611} |
| `webBotAuthPssKb` | {'int': 3611} |
| `websockifyPssKb` | {'int': 3611} |
| `windowRouterPssKb` | {'int': 3611} |
| `x11vncPssKb` | {'int': 3611} |
| `xfcePanelPssKb` | {'int': 3611} |
| `xfwm4PssKb` | {'int': 3611} |
| `xvfbPssKb` | {'int': 3611} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 753} |
| `kind` | {'str': 753} |
| `source` | {'str': 753} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3611 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
