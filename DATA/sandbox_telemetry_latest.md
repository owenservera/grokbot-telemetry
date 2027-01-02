# sandbox_telemetry_parse — 2027-01-02 05:27:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7277030 lines=10396
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4694 |
| `process_role_sample` | 4694 |
| `store_fuse_start` | 996 |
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
| `chromeBrowserPssKb` | {'int': 4694} |
| `chromeGpuPssKb` | {'int': 4694} |
| `chromeOtherPssKb` | {'int': 4694} |
| `chromeProcesses` | {'int': 4694} |
| `chromeProfiles` | {'int': 4694} |
| `chromeRendererMaxPssKb` | {'int': 4694} |
| `chromeRendererPssKb` | {'int': 4694} |
| `chromeRenderers` | {'int': 4694} |
| `chromeTabs` | {'int': 4694} |
| `chromeTabsProbedProfiles` | {'int': 4694} |
| `chromeUtilityPssKb` | {'int': 4694} |
| `desktopPssKb` | {'int': 4694} |
| `hostPssKb` | {'int': 4694} |
| `initMode` | {'str': 4694} |
| `kind` | {'str': 4694} |
| `memAvailableKb` | {'int': 4694} |
| `memTotalKb` | {'int': 4694} |
| `memoryTuning` | {'bool': 4694} |
| `otherPssKb` | {'int': 4694} |
| `processes` | {'int': 4694} |
| `pssFallbackProcesses` | {'int': 4694} |
| `pssShmemKb` | {'int': 4694} |
| `shmemKb` | {'int': 4694} |
| `systemdProcesses` | {'int': 4694} |
| `systemdPssKb` | {'int': 4694} |
| `tmpfsDevShmKb` | {'int': 4694} |
| `tmpfsOtherKb` | {'int': 4694} |
| `tmpfsRunKb` | {'int': 4694} |
| `tmpfsRunUserKb` | {'int': 4694} |
| `tmpfsTailnetKb` | {'int': 4694} |
| `tmpfsTotalUsedKb` | {'int': 4694} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4694} |
| `boundedLogPssKb` | {'int': 4694} |
| `boxNodeOtherPssKb` | {'int': 4694} |
| `boxSystemPssKb` | {'int': 4694} |
| `cookiePersistPssKb` | {'int': 4694} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4694} |
| `desktopOtherPssKb` | {'int': 4694} |
| `egressTunnelPssKb` | {'int': 4694} |
| `execDaemonPrimaryPssKb` | {'int': 4694} |
| `execDaemonWindowProcesses` | {'int': 4694} |
| `execDaemonWindowPssKb` | {'int': 4694} |
| `exitWatchPssKb` | {'int': 4694} |
| `kind` | {'str': 4694} |
| `memoryTuning` | {'bool': 4694} |
| `memoryWatchPssKb` | {'int': 4694} |
| `picomPssKb` | {'int': 4694} |
| `playwrightServerPssKb` | {'int': 4694} |
| `playwrightWorkerPssKb` | {'int': 4694} |
| `sandHostPssKb` | {'int': 4694} |
| `sessionSyncPssKb` | {'int': 4694} |
| `storeFusePssKb` | {'int': 4694} |
| `supervisorPssKb` | {'int': 4694} |
| `systemdJournaldPssKb` | {'int': 4694} |
| `systemdOtherPssKb` | {'int': 4694} |
| `trustAnchorsPssKb` | {'int': 4694} |
| `uaGovernorPssKb` | {'int': 4694} |
| `unrecognizedNodeProcesses` | {'int': 4694} |
| `unrecognizedNodePssKb` | {'int': 4694} |
| `unrecognizedOtherPssKb` | {'int': 4694} |
| `webBotAuthPssKb` | {'int': 4694} |
| `websockifyPssKb` | {'int': 4694} |
| `windowRouterPssKb` | {'int': 4694} |
| `x11vncPssKb` | {'int': 4694} |
| `xfcePanelPssKb` | {'int': 4694} |
| `xfwm4PssKb` | {'int': 4694} |
| `xvfbPssKb` | {'int': 4694} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 996} |
| `kind` | {'str': 996} |
| `source` | {'str': 996} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4694 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
