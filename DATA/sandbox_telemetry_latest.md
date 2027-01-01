# sandbox_telemetry_parse — 2027-01-01 16:34:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6456647 lines=9221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4165 |
| `process_role_sample` | 4165 |
| `store_fuse_start` | 879 |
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
| `chromeBrowserPssKb` | {'int': 4165} |
| `chromeGpuPssKb` | {'int': 4165} |
| `chromeOtherPssKb` | {'int': 4165} |
| `chromeProcesses` | {'int': 4165} |
| `chromeProfiles` | {'int': 4165} |
| `chromeRendererMaxPssKb` | {'int': 4165} |
| `chromeRendererPssKb` | {'int': 4165} |
| `chromeRenderers` | {'int': 4165} |
| `chromeTabs` | {'int': 4165} |
| `chromeTabsProbedProfiles` | {'int': 4165} |
| `chromeUtilityPssKb` | {'int': 4165} |
| `desktopPssKb` | {'int': 4165} |
| `hostPssKb` | {'int': 4165} |
| `initMode` | {'str': 4165} |
| `kind` | {'str': 4165} |
| `memAvailableKb` | {'int': 4165} |
| `memTotalKb` | {'int': 4165} |
| `memoryTuning` | {'bool': 4165} |
| `otherPssKb` | {'int': 4165} |
| `processes` | {'int': 4165} |
| `pssFallbackProcesses` | {'int': 4165} |
| `pssShmemKb` | {'int': 4165} |
| `shmemKb` | {'int': 4165} |
| `systemdProcesses` | {'int': 4165} |
| `systemdPssKb` | {'int': 4165} |
| `tmpfsDevShmKb` | {'int': 4165} |
| `tmpfsOtherKb` | {'int': 4165} |
| `tmpfsRunKb` | {'int': 4165} |
| `tmpfsRunUserKb` | {'int': 4165} |
| `tmpfsTailnetKb` | {'int': 4165} |
| `tmpfsTotalUsedKb` | {'int': 4165} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4165} |
| `boundedLogPssKb` | {'int': 4165} |
| `boxNodeOtherPssKb` | {'int': 4165} |
| `boxSystemPssKb` | {'int': 4165} |
| `cookiePersistPssKb` | {'int': 4165} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4165} |
| `desktopOtherPssKb` | {'int': 4165} |
| `egressTunnelPssKb` | {'int': 4165} |
| `execDaemonPrimaryPssKb` | {'int': 4165} |
| `execDaemonWindowProcesses` | {'int': 4165} |
| `execDaemonWindowPssKb` | {'int': 4165} |
| `exitWatchPssKb` | {'int': 4165} |
| `kind` | {'str': 4165} |
| `memoryTuning` | {'bool': 4165} |
| `memoryWatchPssKb` | {'int': 4165} |
| `picomPssKb` | {'int': 4165} |
| `playwrightServerPssKb` | {'int': 4165} |
| `playwrightWorkerPssKb` | {'int': 4165} |
| `sandHostPssKb` | {'int': 4165} |
| `sessionSyncPssKb` | {'int': 4165} |
| `storeFusePssKb` | {'int': 4165} |
| `supervisorPssKb` | {'int': 4165} |
| `systemdJournaldPssKb` | {'int': 4165} |
| `systemdOtherPssKb` | {'int': 4165} |
| `trustAnchorsPssKb` | {'int': 4165} |
| `uaGovernorPssKb` | {'int': 4165} |
| `unrecognizedNodeProcesses` | {'int': 4165} |
| `unrecognizedNodePssKb` | {'int': 4165} |
| `unrecognizedOtherPssKb` | {'int': 4165} |
| `webBotAuthPssKb` | {'int': 4165} |
| `websockifyPssKb` | {'int': 4165} |
| `windowRouterPssKb` | {'int': 4165} |
| `x11vncPssKb` | {'int': 4165} |
| `xfcePanelPssKb` | {'int': 4165} |
| `xfwm4PssKb` | {'int': 4165} |
| `xvfbPssKb` | {'int': 4165} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 879} |
| `kind` | {'str': 879} |
| `source` | {'str': 879} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4165 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
