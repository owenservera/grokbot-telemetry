# sandbox_telemetry_parse — 2027-01-01 02:26:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5536775 lines=7900
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3572 |
| `process_role_sample` | 3572 |
| `store_fuse_start` | 744 |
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
| `chromeBrowserPssKb` | {'int': 3572} |
| `chromeGpuPssKb` | {'int': 3572} |
| `chromeOtherPssKb` | {'int': 3572} |
| `chromeProcesses` | {'int': 3572} |
| `chromeProfiles` | {'int': 3572} |
| `chromeRendererMaxPssKb` | {'int': 3572} |
| `chromeRendererPssKb` | {'int': 3572} |
| `chromeRenderers` | {'int': 3572} |
| `chromeTabs` | {'int': 3572} |
| `chromeTabsProbedProfiles` | {'int': 3572} |
| `chromeUtilityPssKb` | {'int': 3572} |
| `desktopPssKb` | {'int': 3572} |
| `hostPssKb` | {'int': 3572} |
| `initMode` | {'str': 3572} |
| `kind` | {'str': 3572} |
| `memAvailableKb` | {'int': 3572} |
| `memTotalKb` | {'int': 3572} |
| `memoryTuning` | {'bool': 3572} |
| `otherPssKb` | {'int': 3572} |
| `processes` | {'int': 3572} |
| `pssFallbackProcesses` | {'int': 3572} |
| `pssShmemKb` | {'int': 3572} |
| `shmemKb` | {'int': 3572} |
| `systemdProcesses` | {'int': 3572} |
| `systemdPssKb` | {'int': 3572} |
| `tmpfsDevShmKb` | {'int': 3572} |
| `tmpfsOtherKb` | {'int': 3572} |
| `tmpfsRunKb` | {'int': 3572} |
| `tmpfsRunUserKb` | {'int': 3572} |
| `tmpfsTailnetKb` | {'int': 3572} |
| `tmpfsTotalUsedKb` | {'int': 3572} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3572} |
| `boundedLogPssKb` | {'int': 3572} |
| `boxNodeOtherPssKb` | {'int': 3572} |
| `boxSystemPssKb` | {'int': 3572} |
| `cookiePersistPssKb` | {'int': 3572} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3572} |
| `desktopOtherPssKb` | {'int': 3572} |
| `egressTunnelPssKb` | {'int': 3572} |
| `execDaemonPrimaryPssKb` | {'int': 3572} |
| `execDaemonWindowProcesses` | {'int': 3572} |
| `execDaemonWindowPssKb` | {'int': 3572} |
| `exitWatchPssKb` | {'int': 3572} |
| `kind` | {'str': 3572} |
| `memoryTuning` | {'bool': 3572} |
| `memoryWatchPssKb` | {'int': 3572} |
| `picomPssKb` | {'int': 3572} |
| `playwrightServerPssKb` | {'int': 3572} |
| `playwrightWorkerPssKb` | {'int': 3572} |
| `sandHostPssKb` | {'int': 3572} |
| `sessionSyncPssKb` | {'int': 3572} |
| `storeFusePssKb` | {'int': 3572} |
| `supervisorPssKb` | {'int': 3572} |
| `systemdJournaldPssKb` | {'int': 3572} |
| `systemdOtherPssKb` | {'int': 3572} |
| `trustAnchorsPssKb` | {'int': 3572} |
| `uaGovernorPssKb` | {'int': 3572} |
| `unrecognizedNodeProcesses` | {'int': 3572} |
| `unrecognizedNodePssKb` | {'int': 3572} |
| `unrecognizedOtherPssKb` | {'int': 3572} |
| `webBotAuthPssKb` | {'int': 3572} |
| `websockifyPssKb` | {'int': 3572} |
| `windowRouterPssKb` | {'int': 3572} |
| `x11vncPssKb` | {'int': 3572} |
| `xfcePanelPssKb` | {'int': 3572} |
| `xfwm4PssKb` | {'int': 3572} |
| `xvfbPssKb` | {'int': 3572} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 744} |
| `kind` | {'str': 744} |
| `source` | {'str': 744} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3572 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
