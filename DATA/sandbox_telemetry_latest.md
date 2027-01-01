# sandbox_telemetry_parse — 2027-01-01 04:10:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5642311 lines=8052
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3640 |
| `process_role_sample` | 3640 |
| `store_fuse_start` | 760 |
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
| `chromeBrowserPssKb` | {'int': 3640} |
| `chromeGpuPssKb` | {'int': 3640} |
| `chromeOtherPssKb` | {'int': 3640} |
| `chromeProcesses` | {'int': 3640} |
| `chromeProfiles` | {'int': 3640} |
| `chromeRendererMaxPssKb` | {'int': 3640} |
| `chromeRendererPssKb` | {'int': 3640} |
| `chromeRenderers` | {'int': 3640} |
| `chromeTabs` | {'int': 3640} |
| `chromeTabsProbedProfiles` | {'int': 3640} |
| `chromeUtilityPssKb` | {'int': 3640} |
| `desktopPssKb` | {'int': 3640} |
| `hostPssKb` | {'int': 3640} |
| `initMode` | {'str': 3640} |
| `kind` | {'str': 3640} |
| `memAvailableKb` | {'int': 3640} |
| `memTotalKb` | {'int': 3640} |
| `memoryTuning` | {'bool': 3640} |
| `otherPssKb` | {'int': 3640} |
| `processes` | {'int': 3640} |
| `pssFallbackProcesses` | {'int': 3640} |
| `pssShmemKb` | {'int': 3640} |
| `shmemKb` | {'int': 3640} |
| `systemdProcesses` | {'int': 3640} |
| `systemdPssKb` | {'int': 3640} |
| `tmpfsDevShmKb` | {'int': 3640} |
| `tmpfsOtherKb` | {'int': 3640} |
| `tmpfsRunKb` | {'int': 3640} |
| `tmpfsRunUserKb` | {'int': 3640} |
| `tmpfsTailnetKb` | {'int': 3640} |
| `tmpfsTotalUsedKb` | {'int': 3640} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3640} |
| `boundedLogPssKb` | {'int': 3640} |
| `boxNodeOtherPssKb` | {'int': 3640} |
| `boxSystemPssKb` | {'int': 3640} |
| `cookiePersistPssKb` | {'int': 3640} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3640} |
| `desktopOtherPssKb` | {'int': 3640} |
| `egressTunnelPssKb` | {'int': 3640} |
| `execDaemonPrimaryPssKb` | {'int': 3640} |
| `execDaemonWindowProcesses` | {'int': 3640} |
| `execDaemonWindowPssKb` | {'int': 3640} |
| `exitWatchPssKb` | {'int': 3640} |
| `kind` | {'str': 3640} |
| `memoryTuning` | {'bool': 3640} |
| `memoryWatchPssKb` | {'int': 3640} |
| `picomPssKb` | {'int': 3640} |
| `playwrightServerPssKb` | {'int': 3640} |
| `playwrightWorkerPssKb` | {'int': 3640} |
| `sandHostPssKb` | {'int': 3640} |
| `sessionSyncPssKb` | {'int': 3640} |
| `storeFusePssKb` | {'int': 3640} |
| `supervisorPssKb` | {'int': 3640} |
| `systemdJournaldPssKb` | {'int': 3640} |
| `systemdOtherPssKb` | {'int': 3640} |
| `trustAnchorsPssKb` | {'int': 3640} |
| `uaGovernorPssKb` | {'int': 3640} |
| `unrecognizedNodeProcesses` | {'int': 3640} |
| `unrecognizedNodePssKb` | {'int': 3640} |
| `unrecognizedOtherPssKb` | {'int': 3640} |
| `webBotAuthPssKb` | {'int': 3640} |
| `websockifyPssKb` | {'int': 3640} |
| `windowRouterPssKb` | {'int': 3640} |
| `x11vncPssKb` | {'int': 3640} |
| `xfcePanelPssKb` | {'int': 3640} |
| `xfwm4PssKb` | {'int': 3640} |
| `xvfbPssKb` | {'int': 3640} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 760} |
| `kind` | {'str': 760} |
| `source` | {'str': 760} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3640 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
