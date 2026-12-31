# sandbox_telemetry_parse — 2027-01-01 00:35:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5424923 lines=7737
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3500 |
| `process_role_sample` | 3500 |
| `store_fuse_start` | 725 |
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
| `chromeBrowserPssKb` | {'int': 3500} |
| `chromeGpuPssKb` | {'int': 3500} |
| `chromeOtherPssKb` | {'int': 3500} |
| `chromeProcesses` | {'int': 3500} |
| `chromeProfiles` | {'int': 3500} |
| `chromeRendererMaxPssKb` | {'int': 3500} |
| `chromeRendererPssKb` | {'int': 3500} |
| `chromeRenderers` | {'int': 3500} |
| `chromeTabs` | {'int': 3500} |
| `chromeTabsProbedProfiles` | {'int': 3500} |
| `chromeUtilityPssKb` | {'int': 3500} |
| `desktopPssKb` | {'int': 3500} |
| `hostPssKb` | {'int': 3500} |
| `initMode` | {'str': 3500} |
| `kind` | {'str': 3500} |
| `memAvailableKb` | {'int': 3500} |
| `memTotalKb` | {'int': 3500} |
| `memoryTuning` | {'bool': 3500} |
| `otherPssKb` | {'int': 3500} |
| `processes` | {'int': 3500} |
| `pssFallbackProcesses` | {'int': 3500} |
| `pssShmemKb` | {'int': 3500} |
| `shmemKb` | {'int': 3500} |
| `systemdProcesses` | {'int': 3500} |
| `systemdPssKb` | {'int': 3500} |
| `tmpfsDevShmKb` | {'int': 3500} |
| `tmpfsOtherKb` | {'int': 3500} |
| `tmpfsRunKb` | {'int': 3500} |
| `tmpfsRunUserKb` | {'int': 3500} |
| `tmpfsTailnetKb` | {'int': 3500} |
| `tmpfsTotalUsedKb` | {'int': 3500} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3500} |
| `boundedLogPssKb` | {'int': 3500} |
| `boxNodeOtherPssKb` | {'int': 3500} |
| `boxSystemPssKb` | {'int': 3500} |
| `cookiePersistPssKb` | {'int': 3500} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3500} |
| `desktopOtherPssKb` | {'int': 3500} |
| `egressTunnelPssKb` | {'int': 3500} |
| `execDaemonPrimaryPssKb` | {'int': 3500} |
| `execDaemonWindowProcesses` | {'int': 3500} |
| `execDaemonWindowPssKb` | {'int': 3500} |
| `exitWatchPssKb` | {'int': 3500} |
| `kind` | {'str': 3500} |
| `memoryTuning` | {'bool': 3500} |
| `memoryWatchPssKb` | {'int': 3500} |
| `picomPssKb` | {'int': 3500} |
| `playwrightServerPssKb` | {'int': 3500} |
| `playwrightWorkerPssKb` | {'int': 3500} |
| `sandHostPssKb` | {'int': 3500} |
| `sessionSyncPssKb` | {'int': 3500} |
| `storeFusePssKb` | {'int': 3500} |
| `supervisorPssKb` | {'int': 3500} |
| `systemdJournaldPssKb` | {'int': 3500} |
| `systemdOtherPssKb` | {'int': 3500} |
| `trustAnchorsPssKb` | {'int': 3500} |
| `uaGovernorPssKb` | {'int': 3500} |
| `unrecognizedNodeProcesses` | {'int': 3500} |
| `unrecognizedNodePssKb` | {'int': 3500} |
| `unrecognizedOtherPssKb` | {'int': 3500} |
| `webBotAuthPssKb` | {'int': 3500} |
| `websockifyPssKb` | {'int': 3500} |
| `windowRouterPssKb` | {'int': 3500} |
| `x11vncPssKb` | {'int': 3500} |
| `xfcePanelPssKb` | {'int': 3500} |
| `xfwm4PssKb` | {'int': 3500} |
| `xvfbPssKb` | {'int': 3500} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 725} |
| `kind` | {'str': 725} |
| `source` | {'str': 725} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3500 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
