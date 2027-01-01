# sandbox_telemetry_parse — 2027-01-01 20:41:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6702413 lines=9582
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4323 |
| `process_role_sample` | 4323 |
| `store_fuse_start` | 924 |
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
| `chromeBrowserPssKb` | {'int': 4323} |
| `chromeGpuPssKb` | {'int': 4323} |
| `chromeOtherPssKb` | {'int': 4323} |
| `chromeProcesses` | {'int': 4323} |
| `chromeProfiles` | {'int': 4323} |
| `chromeRendererMaxPssKb` | {'int': 4323} |
| `chromeRendererPssKb` | {'int': 4323} |
| `chromeRenderers` | {'int': 4323} |
| `chromeTabs` | {'int': 4323} |
| `chromeTabsProbedProfiles` | {'int': 4323} |
| `chromeUtilityPssKb` | {'int': 4323} |
| `desktopPssKb` | {'int': 4323} |
| `hostPssKb` | {'int': 4323} |
| `initMode` | {'str': 4323} |
| `kind` | {'str': 4323} |
| `memAvailableKb` | {'int': 4323} |
| `memTotalKb` | {'int': 4323} |
| `memoryTuning` | {'bool': 4323} |
| `otherPssKb` | {'int': 4323} |
| `processes` | {'int': 4323} |
| `pssFallbackProcesses` | {'int': 4323} |
| `pssShmemKb` | {'int': 4323} |
| `shmemKb` | {'int': 4323} |
| `systemdProcesses` | {'int': 4323} |
| `systemdPssKb` | {'int': 4323} |
| `tmpfsDevShmKb` | {'int': 4323} |
| `tmpfsOtherKb` | {'int': 4323} |
| `tmpfsRunKb` | {'int': 4323} |
| `tmpfsRunUserKb` | {'int': 4323} |
| `tmpfsTailnetKb` | {'int': 4323} |
| `tmpfsTotalUsedKb` | {'int': 4323} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4323} |
| `boundedLogPssKb` | {'int': 4323} |
| `boxNodeOtherPssKb` | {'int': 4323} |
| `boxSystemPssKb` | {'int': 4323} |
| `cookiePersistPssKb` | {'int': 4323} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4323} |
| `desktopOtherPssKb` | {'int': 4323} |
| `egressTunnelPssKb` | {'int': 4323} |
| `execDaemonPrimaryPssKb` | {'int': 4323} |
| `execDaemonWindowProcesses` | {'int': 4323} |
| `execDaemonWindowPssKb` | {'int': 4323} |
| `exitWatchPssKb` | {'int': 4323} |
| `kind` | {'str': 4323} |
| `memoryTuning` | {'bool': 4323} |
| `memoryWatchPssKb` | {'int': 4323} |
| `picomPssKb` | {'int': 4323} |
| `playwrightServerPssKb` | {'int': 4323} |
| `playwrightWorkerPssKb` | {'int': 4323} |
| `sandHostPssKb` | {'int': 4323} |
| `sessionSyncPssKb` | {'int': 4323} |
| `storeFusePssKb` | {'int': 4323} |
| `supervisorPssKb` | {'int': 4323} |
| `systemdJournaldPssKb` | {'int': 4323} |
| `systemdOtherPssKb` | {'int': 4323} |
| `trustAnchorsPssKb` | {'int': 4323} |
| `uaGovernorPssKb` | {'int': 4323} |
| `unrecognizedNodeProcesses` | {'int': 4323} |
| `unrecognizedNodePssKb` | {'int': 4323} |
| `unrecognizedOtherPssKb` | {'int': 4323} |
| `webBotAuthPssKb` | {'int': 4323} |
| `websockifyPssKb` | {'int': 4323} |
| `windowRouterPssKb` | {'int': 4323} |
| `x11vncPssKb` | {'int': 4323} |
| `xfcePanelPssKb` | {'int': 4323} |
| `xfwm4PssKb` | {'int': 4323} |
| `xvfbPssKb` | {'int': 4323} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 924} |
| `kind` | {'str': 924} |
| `source` | {'str': 924} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4323 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
