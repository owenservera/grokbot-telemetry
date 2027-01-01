# sandbox_telemetry_parse — 2027-01-01 14:13:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6283594 lines=8981
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4053 |
| `process_role_sample` | 4053 |
| `store_fuse_start` | 863 |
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
| `chromeBrowserPssKb` | {'int': 4053} |
| `chromeGpuPssKb` | {'int': 4053} |
| `chromeOtherPssKb` | {'int': 4053} |
| `chromeProcesses` | {'int': 4053} |
| `chromeProfiles` | {'int': 4053} |
| `chromeRendererMaxPssKb` | {'int': 4053} |
| `chromeRendererPssKb` | {'int': 4053} |
| `chromeRenderers` | {'int': 4053} |
| `chromeTabs` | {'int': 4053} |
| `chromeTabsProbedProfiles` | {'int': 4053} |
| `chromeUtilityPssKb` | {'int': 4053} |
| `desktopPssKb` | {'int': 4053} |
| `hostPssKb` | {'int': 4053} |
| `initMode` | {'str': 4053} |
| `kind` | {'str': 4053} |
| `memAvailableKb` | {'int': 4053} |
| `memTotalKb` | {'int': 4053} |
| `memoryTuning` | {'bool': 4053} |
| `otherPssKb` | {'int': 4053} |
| `processes` | {'int': 4053} |
| `pssFallbackProcesses` | {'int': 4053} |
| `pssShmemKb` | {'int': 4053} |
| `shmemKb` | {'int': 4053} |
| `systemdProcesses` | {'int': 4053} |
| `systemdPssKb` | {'int': 4053} |
| `tmpfsDevShmKb` | {'int': 4053} |
| `tmpfsOtherKb` | {'int': 4053} |
| `tmpfsRunKb` | {'int': 4053} |
| `tmpfsRunUserKb` | {'int': 4053} |
| `tmpfsTailnetKb` | {'int': 4053} |
| `tmpfsTotalUsedKb` | {'int': 4053} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4053} |
| `boundedLogPssKb` | {'int': 4053} |
| `boxNodeOtherPssKb` | {'int': 4053} |
| `boxSystemPssKb` | {'int': 4053} |
| `cookiePersistPssKb` | {'int': 4053} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4053} |
| `desktopOtherPssKb` | {'int': 4053} |
| `egressTunnelPssKb` | {'int': 4053} |
| `execDaemonPrimaryPssKb` | {'int': 4053} |
| `execDaemonWindowProcesses` | {'int': 4053} |
| `execDaemonWindowPssKb` | {'int': 4053} |
| `exitWatchPssKb` | {'int': 4053} |
| `kind` | {'str': 4053} |
| `memoryTuning` | {'bool': 4053} |
| `memoryWatchPssKb` | {'int': 4053} |
| `picomPssKb` | {'int': 4053} |
| `playwrightServerPssKb` | {'int': 4053} |
| `playwrightWorkerPssKb` | {'int': 4053} |
| `sandHostPssKb` | {'int': 4053} |
| `sessionSyncPssKb` | {'int': 4053} |
| `storeFusePssKb` | {'int': 4053} |
| `supervisorPssKb` | {'int': 4053} |
| `systemdJournaldPssKb` | {'int': 4053} |
| `systemdOtherPssKb` | {'int': 4053} |
| `trustAnchorsPssKb` | {'int': 4053} |
| `uaGovernorPssKb` | {'int': 4053} |
| `unrecognizedNodeProcesses` | {'int': 4053} |
| `unrecognizedNodePssKb` | {'int': 4053} |
| `unrecognizedOtherPssKb` | {'int': 4053} |
| `webBotAuthPssKb` | {'int': 4053} |
| `websockifyPssKb` | {'int': 4053} |
| `windowRouterPssKb` | {'int': 4053} |
| `x11vncPssKb` | {'int': 4053} |
| `xfcePanelPssKb` | {'int': 4053} |
| `xfwm4PssKb` | {'int': 4053} |
| `xvfbPssKb` | {'int': 4053} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 863} |
| `kind` | {'str': 863} |
| `source` | {'str': 863} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4053 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
