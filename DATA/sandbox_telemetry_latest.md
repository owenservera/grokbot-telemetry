# sandbox_telemetry_parse — 2027-01-01 11:43:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6139166 lines=8771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3960 |
| `process_role_sample` | 3960 |
| `store_fuse_start` | 839 |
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
| `chromeBrowserPssKb` | {'int': 3960} |
| `chromeGpuPssKb` | {'int': 3960} |
| `chromeOtherPssKb` | {'int': 3960} |
| `chromeProcesses` | {'int': 3960} |
| `chromeProfiles` | {'int': 3960} |
| `chromeRendererMaxPssKb` | {'int': 3960} |
| `chromeRendererPssKb` | {'int': 3960} |
| `chromeRenderers` | {'int': 3960} |
| `chromeTabs` | {'int': 3960} |
| `chromeTabsProbedProfiles` | {'int': 3960} |
| `chromeUtilityPssKb` | {'int': 3960} |
| `desktopPssKb` | {'int': 3960} |
| `hostPssKb` | {'int': 3960} |
| `initMode` | {'str': 3960} |
| `kind` | {'str': 3960} |
| `memAvailableKb` | {'int': 3960} |
| `memTotalKb` | {'int': 3960} |
| `memoryTuning` | {'bool': 3960} |
| `otherPssKb` | {'int': 3960} |
| `processes` | {'int': 3960} |
| `pssFallbackProcesses` | {'int': 3960} |
| `pssShmemKb` | {'int': 3960} |
| `shmemKb` | {'int': 3960} |
| `systemdProcesses` | {'int': 3960} |
| `systemdPssKb` | {'int': 3960} |
| `tmpfsDevShmKb` | {'int': 3960} |
| `tmpfsOtherKb` | {'int': 3960} |
| `tmpfsRunKb` | {'int': 3960} |
| `tmpfsRunUserKb` | {'int': 3960} |
| `tmpfsTailnetKb` | {'int': 3960} |
| `tmpfsTotalUsedKb` | {'int': 3960} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3960} |
| `boundedLogPssKb` | {'int': 3960} |
| `boxNodeOtherPssKb` | {'int': 3960} |
| `boxSystemPssKb` | {'int': 3960} |
| `cookiePersistPssKb` | {'int': 3960} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3960} |
| `desktopOtherPssKb` | {'int': 3960} |
| `egressTunnelPssKb` | {'int': 3960} |
| `execDaemonPrimaryPssKb` | {'int': 3960} |
| `execDaemonWindowProcesses` | {'int': 3960} |
| `execDaemonWindowPssKb` | {'int': 3960} |
| `exitWatchPssKb` | {'int': 3960} |
| `kind` | {'str': 3960} |
| `memoryTuning` | {'bool': 3960} |
| `memoryWatchPssKb` | {'int': 3960} |
| `picomPssKb` | {'int': 3960} |
| `playwrightServerPssKb` | {'int': 3960} |
| `playwrightWorkerPssKb` | {'int': 3960} |
| `sandHostPssKb` | {'int': 3960} |
| `sessionSyncPssKb` | {'int': 3960} |
| `storeFusePssKb` | {'int': 3960} |
| `supervisorPssKb` | {'int': 3960} |
| `systemdJournaldPssKb` | {'int': 3960} |
| `systemdOtherPssKb` | {'int': 3960} |
| `trustAnchorsPssKb` | {'int': 3960} |
| `uaGovernorPssKb` | {'int': 3960} |
| `unrecognizedNodeProcesses` | {'int': 3960} |
| `unrecognizedNodePssKb` | {'int': 3960} |
| `unrecognizedOtherPssKb` | {'int': 3960} |
| `webBotAuthPssKb` | {'int': 3960} |
| `websockifyPssKb` | {'int': 3960} |
| `windowRouterPssKb` | {'int': 3960} |
| `x11vncPssKb` | {'int': 3960} |
| `xfcePanelPssKb` | {'int': 3960} |
| `xfwm4PssKb` | {'int': 3960} |
| `xvfbPssKb` | {'int': 3960} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 839} |
| `kind` | {'str': 839} |
| `source` | {'str': 839} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3960 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
