# sandbox_telemetry_parse — 2027-01-02 06:55:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7373376 lines=10536
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4756 |
| `process_role_sample` | 4756 |
| `store_fuse_start` | 1012 |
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
| `chromeBrowserPssKb` | {'int': 4756} |
| `chromeGpuPssKb` | {'int': 4756} |
| `chromeOtherPssKb` | {'int': 4756} |
| `chromeProcesses` | {'int': 4756} |
| `chromeProfiles` | {'int': 4756} |
| `chromeRendererMaxPssKb` | {'int': 4756} |
| `chromeRendererPssKb` | {'int': 4756} |
| `chromeRenderers` | {'int': 4756} |
| `chromeTabs` | {'int': 4756} |
| `chromeTabsProbedProfiles` | {'int': 4756} |
| `chromeUtilityPssKb` | {'int': 4756} |
| `desktopPssKb` | {'int': 4756} |
| `hostPssKb` | {'int': 4756} |
| `initMode` | {'str': 4756} |
| `kind` | {'str': 4756} |
| `memAvailableKb` | {'int': 4756} |
| `memTotalKb` | {'int': 4756} |
| `memoryTuning` | {'bool': 4756} |
| `otherPssKb` | {'int': 4756} |
| `processes` | {'int': 4756} |
| `pssFallbackProcesses` | {'int': 4756} |
| `pssShmemKb` | {'int': 4756} |
| `shmemKb` | {'int': 4756} |
| `systemdProcesses` | {'int': 4756} |
| `systemdPssKb` | {'int': 4756} |
| `tmpfsDevShmKb` | {'int': 4756} |
| `tmpfsOtherKb` | {'int': 4756} |
| `tmpfsRunKb` | {'int': 4756} |
| `tmpfsRunUserKb` | {'int': 4756} |
| `tmpfsTailnetKb` | {'int': 4756} |
| `tmpfsTotalUsedKb` | {'int': 4756} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4756} |
| `boundedLogPssKb` | {'int': 4756} |
| `boxNodeOtherPssKb` | {'int': 4756} |
| `boxSystemPssKb` | {'int': 4756} |
| `cookiePersistPssKb` | {'int': 4756} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4756} |
| `desktopOtherPssKb` | {'int': 4756} |
| `egressTunnelPssKb` | {'int': 4756} |
| `execDaemonPrimaryPssKb` | {'int': 4756} |
| `execDaemonWindowProcesses` | {'int': 4756} |
| `execDaemonWindowPssKb` | {'int': 4756} |
| `exitWatchPssKb` | {'int': 4756} |
| `kind` | {'str': 4756} |
| `memoryTuning` | {'bool': 4756} |
| `memoryWatchPssKb` | {'int': 4756} |
| `picomPssKb` | {'int': 4756} |
| `playwrightServerPssKb` | {'int': 4756} |
| `playwrightWorkerPssKb` | {'int': 4756} |
| `sandHostPssKb` | {'int': 4756} |
| `sessionSyncPssKb` | {'int': 4756} |
| `storeFusePssKb` | {'int': 4756} |
| `supervisorPssKb` | {'int': 4756} |
| `systemdJournaldPssKb` | {'int': 4756} |
| `systemdOtherPssKb` | {'int': 4756} |
| `trustAnchorsPssKb` | {'int': 4756} |
| `uaGovernorPssKb` | {'int': 4756} |
| `unrecognizedNodeProcesses` | {'int': 4756} |
| `unrecognizedNodePssKb` | {'int': 4756} |
| `unrecognizedOtherPssKb` | {'int': 4756} |
| `webBotAuthPssKb` | {'int': 4756} |
| `websockifyPssKb` | {'int': 4756} |
| `windowRouterPssKb` | {'int': 4756} |
| `x11vncPssKb` | {'int': 4756} |
| `xfcePanelPssKb` | {'int': 4756} |
| `xfwm4PssKb` | {'int': 4756} |
| `xvfbPssKb` | {'int': 4756} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1012} |
| `kind` | {'str': 1012} |
| `source` | {'str': 1012} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4756 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
