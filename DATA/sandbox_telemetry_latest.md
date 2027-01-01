# sandbox_telemetry_parse — 2027-01-01 15:28:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6361126 lines=9092
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4103 |
| `process_role_sample` | 4103 |
| `store_fuse_start` | 874 |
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
| `chromeBrowserPssKb` | {'int': 4103} |
| `chromeGpuPssKb` | {'int': 4103} |
| `chromeOtherPssKb` | {'int': 4103} |
| `chromeProcesses` | {'int': 4103} |
| `chromeProfiles` | {'int': 4103} |
| `chromeRendererMaxPssKb` | {'int': 4103} |
| `chromeRendererPssKb` | {'int': 4103} |
| `chromeRenderers` | {'int': 4103} |
| `chromeTabs` | {'int': 4103} |
| `chromeTabsProbedProfiles` | {'int': 4103} |
| `chromeUtilityPssKb` | {'int': 4103} |
| `desktopPssKb` | {'int': 4103} |
| `hostPssKb` | {'int': 4103} |
| `initMode` | {'str': 4103} |
| `kind` | {'str': 4103} |
| `memAvailableKb` | {'int': 4103} |
| `memTotalKb` | {'int': 4103} |
| `memoryTuning` | {'bool': 4103} |
| `otherPssKb` | {'int': 4103} |
| `processes` | {'int': 4103} |
| `pssFallbackProcesses` | {'int': 4103} |
| `pssShmemKb` | {'int': 4103} |
| `shmemKb` | {'int': 4103} |
| `systemdProcesses` | {'int': 4103} |
| `systemdPssKb` | {'int': 4103} |
| `tmpfsDevShmKb` | {'int': 4103} |
| `tmpfsOtherKb` | {'int': 4103} |
| `tmpfsRunKb` | {'int': 4103} |
| `tmpfsRunUserKb` | {'int': 4103} |
| `tmpfsTailnetKb` | {'int': 4103} |
| `tmpfsTotalUsedKb` | {'int': 4103} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4103} |
| `boundedLogPssKb` | {'int': 4103} |
| `boxNodeOtherPssKb` | {'int': 4103} |
| `boxSystemPssKb` | {'int': 4103} |
| `cookiePersistPssKb` | {'int': 4103} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4103} |
| `desktopOtherPssKb` | {'int': 4103} |
| `egressTunnelPssKb` | {'int': 4103} |
| `execDaemonPrimaryPssKb` | {'int': 4103} |
| `execDaemonWindowProcesses` | {'int': 4103} |
| `execDaemonWindowPssKb` | {'int': 4103} |
| `exitWatchPssKb` | {'int': 4103} |
| `kind` | {'str': 4103} |
| `memoryTuning` | {'bool': 4103} |
| `memoryWatchPssKb` | {'int': 4103} |
| `picomPssKb` | {'int': 4103} |
| `playwrightServerPssKb` | {'int': 4103} |
| `playwrightWorkerPssKb` | {'int': 4103} |
| `sandHostPssKb` | {'int': 4103} |
| `sessionSyncPssKb` | {'int': 4103} |
| `storeFusePssKb` | {'int': 4103} |
| `supervisorPssKb` | {'int': 4103} |
| `systemdJournaldPssKb` | {'int': 4103} |
| `systemdOtherPssKb` | {'int': 4103} |
| `trustAnchorsPssKb` | {'int': 4103} |
| `uaGovernorPssKb` | {'int': 4103} |
| `unrecognizedNodeProcesses` | {'int': 4103} |
| `unrecognizedNodePssKb` | {'int': 4103} |
| `unrecognizedOtherPssKb` | {'int': 4103} |
| `webBotAuthPssKb` | {'int': 4103} |
| `websockifyPssKb` | {'int': 4103} |
| `windowRouterPssKb` | {'int': 4103} |
| `x11vncPssKb` | {'int': 4103} |
| `xfcePanelPssKb` | {'int': 4103} |
| `xfwm4PssKb` | {'int': 4103} |
| `xvfbPssKb` | {'int': 4103} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4103 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
