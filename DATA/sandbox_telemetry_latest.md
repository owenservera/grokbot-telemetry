# sandbox_telemetry_parse — 2027-01-02 07:25:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7405840 lines=10581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4777 |
| `process_role_sample` | 4777 |
| `store_fuse_start` | 1015 |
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
| `chromeBrowserPssKb` | {'int': 4777} |
| `chromeGpuPssKb` | {'int': 4777} |
| `chromeOtherPssKb` | {'int': 4777} |
| `chromeProcesses` | {'int': 4777} |
| `chromeProfiles` | {'int': 4777} |
| `chromeRendererMaxPssKb` | {'int': 4777} |
| `chromeRendererPssKb` | {'int': 4777} |
| `chromeRenderers` | {'int': 4777} |
| `chromeTabs` | {'int': 4777} |
| `chromeTabsProbedProfiles` | {'int': 4777} |
| `chromeUtilityPssKb` | {'int': 4777} |
| `desktopPssKb` | {'int': 4777} |
| `hostPssKb` | {'int': 4777} |
| `initMode` | {'str': 4777} |
| `kind` | {'str': 4777} |
| `memAvailableKb` | {'int': 4777} |
| `memTotalKb` | {'int': 4777} |
| `memoryTuning` | {'bool': 4777} |
| `otherPssKb` | {'int': 4777} |
| `processes` | {'int': 4777} |
| `pssFallbackProcesses` | {'int': 4777} |
| `pssShmemKb` | {'int': 4777} |
| `shmemKb` | {'int': 4777} |
| `systemdProcesses` | {'int': 4777} |
| `systemdPssKb` | {'int': 4777} |
| `tmpfsDevShmKb` | {'int': 4777} |
| `tmpfsOtherKb` | {'int': 4777} |
| `tmpfsRunKb` | {'int': 4777} |
| `tmpfsRunUserKb` | {'int': 4777} |
| `tmpfsTailnetKb` | {'int': 4777} |
| `tmpfsTotalUsedKb` | {'int': 4777} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4777} |
| `boundedLogPssKb` | {'int': 4777} |
| `boxNodeOtherPssKb` | {'int': 4777} |
| `boxSystemPssKb` | {'int': 4777} |
| `cookiePersistPssKb` | {'int': 4777} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4777} |
| `desktopOtherPssKb` | {'int': 4777} |
| `egressTunnelPssKb` | {'int': 4777} |
| `execDaemonPrimaryPssKb` | {'int': 4777} |
| `execDaemonWindowProcesses` | {'int': 4777} |
| `execDaemonWindowPssKb` | {'int': 4777} |
| `exitWatchPssKb` | {'int': 4777} |
| `kind` | {'str': 4777} |
| `memoryTuning` | {'bool': 4777} |
| `memoryWatchPssKb` | {'int': 4777} |
| `picomPssKb` | {'int': 4777} |
| `playwrightServerPssKb` | {'int': 4777} |
| `playwrightWorkerPssKb` | {'int': 4777} |
| `sandHostPssKb` | {'int': 4777} |
| `sessionSyncPssKb` | {'int': 4777} |
| `storeFusePssKb` | {'int': 4777} |
| `supervisorPssKb` | {'int': 4777} |
| `systemdJournaldPssKb` | {'int': 4777} |
| `systemdOtherPssKb` | {'int': 4777} |
| `trustAnchorsPssKb` | {'int': 4777} |
| `uaGovernorPssKb` | {'int': 4777} |
| `unrecognizedNodeProcesses` | {'int': 4777} |
| `unrecognizedNodePssKb` | {'int': 4777} |
| `unrecognizedOtherPssKb` | {'int': 4777} |
| `webBotAuthPssKb` | {'int': 4777} |
| `websockifyPssKb` | {'int': 4777} |
| `windowRouterPssKb` | {'int': 4777} |
| `x11vncPssKb` | {'int': 4777} |
| `xfcePanelPssKb` | {'int': 4777} |
| `xfwm4PssKb` | {'int': 4777} |
| `xvfbPssKb` | {'int': 4777} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1015} |
| `kind` | {'str': 1015} |
| `source` | {'str': 1015} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4777 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
