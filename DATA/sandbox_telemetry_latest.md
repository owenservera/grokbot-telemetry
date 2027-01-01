# sandbox_telemetry_parse — 2027-01-01 02:03:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5508793 lines=7859
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3554 |
| `process_role_sample` | 3554 |
| `store_fuse_start` | 739 |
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
| `chromeBrowserPssKb` | {'int': 3554} |
| `chromeGpuPssKb` | {'int': 3554} |
| `chromeOtherPssKb` | {'int': 3554} |
| `chromeProcesses` | {'int': 3554} |
| `chromeProfiles` | {'int': 3554} |
| `chromeRendererMaxPssKb` | {'int': 3554} |
| `chromeRendererPssKb` | {'int': 3554} |
| `chromeRenderers` | {'int': 3554} |
| `chromeTabs` | {'int': 3554} |
| `chromeTabsProbedProfiles` | {'int': 3554} |
| `chromeUtilityPssKb` | {'int': 3554} |
| `desktopPssKb` | {'int': 3554} |
| `hostPssKb` | {'int': 3554} |
| `initMode` | {'str': 3554} |
| `kind` | {'str': 3554} |
| `memAvailableKb` | {'int': 3554} |
| `memTotalKb` | {'int': 3554} |
| `memoryTuning` | {'bool': 3554} |
| `otherPssKb` | {'int': 3554} |
| `processes` | {'int': 3554} |
| `pssFallbackProcesses` | {'int': 3554} |
| `pssShmemKb` | {'int': 3554} |
| `shmemKb` | {'int': 3554} |
| `systemdProcesses` | {'int': 3554} |
| `systemdPssKb` | {'int': 3554} |
| `tmpfsDevShmKb` | {'int': 3554} |
| `tmpfsOtherKb` | {'int': 3554} |
| `tmpfsRunKb` | {'int': 3554} |
| `tmpfsRunUserKb` | {'int': 3554} |
| `tmpfsTailnetKb` | {'int': 3554} |
| `tmpfsTotalUsedKb` | {'int': 3554} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3554} |
| `boundedLogPssKb` | {'int': 3554} |
| `boxNodeOtherPssKb` | {'int': 3554} |
| `boxSystemPssKb` | {'int': 3554} |
| `cookiePersistPssKb` | {'int': 3554} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3554} |
| `desktopOtherPssKb` | {'int': 3554} |
| `egressTunnelPssKb` | {'int': 3554} |
| `execDaemonPrimaryPssKb` | {'int': 3554} |
| `execDaemonWindowProcesses` | {'int': 3554} |
| `execDaemonWindowPssKb` | {'int': 3554} |
| `exitWatchPssKb` | {'int': 3554} |
| `kind` | {'str': 3554} |
| `memoryTuning` | {'bool': 3554} |
| `memoryWatchPssKb` | {'int': 3554} |
| `picomPssKb` | {'int': 3554} |
| `playwrightServerPssKb` | {'int': 3554} |
| `playwrightWorkerPssKb` | {'int': 3554} |
| `sandHostPssKb` | {'int': 3554} |
| `sessionSyncPssKb` | {'int': 3554} |
| `storeFusePssKb` | {'int': 3554} |
| `supervisorPssKb` | {'int': 3554} |
| `systemdJournaldPssKb` | {'int': 3554} |
| `systemdOtherPssKb` | {'int': 3554} |
| `trustAnchorsPssKb` | {'int': 3554} |
| `uaGovernorPssKb` | {'int': 3554} |
| `unrecognizedNodeProcesses` | {'int': 3554} |
| `unrecognizedNodePssKb` | {'int': 3554} |
| `unrecognizedOtherPssKb` | {'int': 3554} |
| `webBotAuthPssKb` | {'int': 3554} |
| `websockifyPssKb` | {'int': 3554} |
| `windowRouterPssKb` | {'int': 3554} |
| `x11vncPssKb` | {'int': 3554} |
| `xfcePanelPssKb` | {'int': 3554} |
| `xfwm4PssKb` | {'int': 3554} |
| `xvfbPssKb` | {'int': 3554} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 739} |
| `kind` | {'str': 739} |
| `source` | {'str': 739} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3554 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
