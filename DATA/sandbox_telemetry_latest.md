# sandbox_telemetry_parse — 2027-01-01 13:04:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6212212 lines=8878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4007 |
| `process_role_sample` | 4007 |
| `store_fuse_start` | 852 |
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
| `chromeBrowserPssKb` | {'int': 4007} |
| `chromeGpuPssKb` | {'int': 4007} |
| `chromeOtherPssKb` | {'int': 4007} |
| `chromeProcesses` | {'int': 4007} |
| `chromeProfiles` | {'int': 4007} |
| `chromeRendererMaxPssKb` | {'int': 4007} |
| `chromeRendererPssKb` | {'int': 4007} |
| `chromeRenderers` | {'int': 4007} |
| `chromeTabs` | {'int': 4007} |
| `chromeTabsProbedProfiles` | {'int': 4007} |
| `chromeUtilityPssKb` | {'int': 4007} |
| `desktopPssKb` | {'int': 4007} |
| `hostPssKb` | {'int': 4007} |
| `initMode` | {'str': 4007} |
| `kind` | {'str': 4007} |
| `memAvailableKb` | {'int': 4007} |
| `memTotalKb` | {'int': 4007} |
| `memoryTuning` | {'bool': 4007} |
| `otherPssKb` | {'int': 4007} |
| `processes` | {'int': 4007} |
| `pssFallbackProcesses` | {'int': 4007} |
| `pssShmemKb` | {'int': 4007} |
| `shmemKb` | {'int': 4007} |
| `systemdProcesses` | {'int': 4007} |
| `systemdPssKb` | {'int': 4007} |
| `tmpfsDevShmKb` | {'int': 4007} |
| `tmpfsOtherKb` | {'int': 4007} |
| `tmpfsRunKb` | {'int': 4007} |
| `tmpfsRunUserKb` | {'int': 4007} |
| `tmpfsTailnetKb` | {'int': 4007} |
| `tmpfsTotalUsedKb` | {'int': 4007} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4007} |
| `boundedLogPssKb` | {'int': 4007} |
| `boxNodeOtherPssKb` | {'int': 4007} |
| `boxSystemPssKb` | {'int': 4007} |
| `cookiePersistPssKb` | {'int': 4007} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4007} |
| `desktopOtherPssKb` | {'int': 4007} |
| `egressTunnelPssKb` | {'int': 4007} |
| `execDaemonPrimaryPssKb` | {'int': 4007} |
| `execDaemonWindowProcesses` | {'int': 4007} |
| `execDaemonWindowPssKb` | {'int': 4007} |
| `exitWatchPssKb` | {'int': 4007} |
| `kind` | {'str': 4007} |
| `memoryTuning` | {'bool': 4007} |
| `memoryWatchPssKb` | {'int': 4007} |
| `picomPssKb` | {'int': 4007} |
| `playwrightServerPssKb` | {'int': 4007} |
| `playwrightWorkerPssKb` | {'int': 4007} |
| `sandHostPssKb` | {'int': 4007} |
| `sessionSyncPssKb` | {'int': 4007} |
| `storeFusePssKb` | {'int': 4007} |
| `supervisorPssKb` | {'int': 4007} |
| `systemdJournaldPssKb` | {'int': 4007} |
| `systemdOtherPssKb` | {'int': 4007} |
| `trustAnchorsPssKb` | {'int': 4007} |
| `uaGovernorPssKb` | {'int': 4007} |
| `unrecognizedNodeProcesses` | {'int': 4007} |
| `unrecognizedNodePssKb` | {'int': 4007} |
| `unrecognizedOtherPssKb` | {'int': 4007} |
| `webBotAuthPssKb` | {'int': 4007} |
| `websockifyPssKb` | {'int': 4007} |
| `windowRouterPssKb` | {'int': 4007} |
| `x11vncPssKb` | {'int': 4007} |
| `xfcePanelPssKb` | {'int': 4007} |
| `xfwm4PssKb` | {'int': 4007} |
| `xvfbPssKb` | {'int': 4007} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 852} |
| `kind` | {'str': 852} |
| `source` | {'str': 852} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4007 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
