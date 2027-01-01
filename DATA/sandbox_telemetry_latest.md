# sandbox_telemetry_parse — 2027-01-01 17:25:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6501826 lines=9288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4194 |
| `process_role_sample` | 4194 |
| `store_fuse_start` | 888 |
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
| `chromeBrowserPssKb` | {'int': 4194} |
| `chromeGpuPssKb` | {'int': 4194} |
| `chromeOtherPssKb` | {'int': 4194} |
| `chromeProcesses` | {'int': 4194} |
| `chromeProfiles` | {'int': 4194} |
| `chromeRendererMaxPssKb` | {'int': 4194} |
| `chromeRendererPssKb` | {'int': 4194} |
| `chromeRenderers` | {'int': 4194} |
| `chromeTabs` | {'int': 4194} |
| `chromeTabsProbedProfiles` | {'int': 4194} |
| `chromeUtilityPssKb` | {'int': 4194} |
| `desktopPssKb` | {'int': 4194} |
| `hostPssKb` | {'int': 4194} |
| `initMode` | {'str': 4194} |
| `kind` | {'str': 4194} |
| `memAvailableKb` | {'int': 4194} |
| `memTotalKb` | {'int': 4194} |
| `memoryTuning` | {'bool': 4194} |
| `otherPssKb` | {'int': 4194} |
| `processes` | {'int': 4194} |
| `pssFallbackProcesses` | {'int': 4194} |
| `pssShmemKb` | {'int': 4194} |
| `shmemKb` | {'int': 4194} |
| `systemdProcesses` | {'int': 4194} |
| `systemdPssKb` | {'int': 4194} |
| `tmpfsDevShmKb` | {'int': 4194} |
| `tmpfsOtherKb` | {'int': 4194} |
| `tmpfsRunKb` | {'int': 4194} |
| `tmpfsRunUserKb` | {'int': 4194} |
| `tmpfsTailnetKb` | {'int': 4194} |
| `tmpfsTotalUsedKb` | {'int': 4194} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4194} |
| `boundedLogPssKb` | {'int': 4194} |
| `boxNodeOtherPssKb` | {'int': 4194} |
| `boxSystemPssKb` | {'int': 4194} |
| `cookiePersistPssKb` | {'int': 4194} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4194} |
| `desktopOtherPssKb` | {'int': 4194} |
| `egressTunnelPssKb` | {'int': 4194} |
| `execDaemonPrimaryPssKb` | {'int': 4194} |
| `execDaemonWindowProcesses` | {'int': 4194} |
| `execDaemonWindowPssKb` | {'int': 4194} |
| `exitWatchPssKb` | {'int': 4194} |
| `kind` | {'str': 4194} |
| `memoryTuning` | {'bool': 4194} |
| `memoryWatchPssKb` | {'int': 4194} |
| `picomPssKb` | {'int': 4194} |
| `playwrightServerPssKb` | {'int': 4194} |
| `playwrightWorkerPssKb` | {'int': 4194} |
| `sandHostPssKb` | {'int': 4194} |
| `sessionSyncPssKb` | {'int': 4194} |
| `storeFusePssKb` | {'int': 4194} |
| `supervisorPssKb` | {'int': 4194} |
| `systemdJournaldPssKb` | {'int': 4194} |
| `systemdOtherPssKb` | {'int': 4194} |
| `trustAnchorsPssKb` | {'int': 4194} |
| `uaGovernorPssKb` | {'int': 4194} |
| `unrecognizedNodeProcesses` | {'int': 4194} |
| `unrecognizedNodePssKb` | {'int': 4194} |
| `unrecognizedOtherPssKb` | {'int': 4194} |
| `webBotAuthPssKb` | {'int': 4194} |
| `websockifyPssKb` | {'int': 4194} |
| `windowRouterPssKb` | {'int': 4194} |
| `x11vncPssKb` | {'int': 4194} |
| `xfcePanelPssKb` | {'int': 4194} |
| `xfwm4PssKb` | {'int': 4194} |
| `xvfbPssKb` | {'int': 4194} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 888} |
| `kind` | {'str': 888} |
| `source` | {'str': 888} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4194 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
