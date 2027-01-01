# sandbox_telemetry_parse — 2027-01-01 21:28:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6759396 lines=9659
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4360 |
| `process_role_sample` | 4360 |
| `store_fuse_start` | 927 |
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
| `chromeBrowserPssKb` | {'int': 4360} |
| `chromeGpuPssKb` | {'int': 4360} |
| `chromeOtherPssKb` | {'int': 4360} |
| `chromeProcesses` | {'int': 4360} |
| `chromeProfiles` | {'int': 4360} |
| `chromeRendererMaxPssKb` | {'int': 4360} |
| `chromeRendererPssKb` | {'int': 4360} |
| `chromeRenderers` | {'int': 4360} |
| `chromeTabs` | {'int': 4360} |
| `chromeTabsProbedProfiles` | {'int': 4360} |
| `chromeUtilityPssKb` | {'int': 4360} |
| `desktopPssKb` | {'int': 4360} |
| `hostPssKb` | {'int': 4360} |
| `initMode` | {'str': 4360} |
| `kind` | {'str': 4360} |
| `memAvailableKb` | {'int': 4360} |
| `memTotalKb` | {'int': 4360} |
| `memoryTuning` | {'bool': 4360} |
| `otherPssKb` | {'int': 4360} |
| `processes` | {'int': 4360} |
| `pssFallbackProcesses` | {'int': 4360} |
| `pssShmemKb` | {'int': 4360} |
| `shmemKb` | {'int': 4360} |
| `systemdProcesses` | {'int': 4360} |
| `systemdPssKb` | {'int': 4360} |
| `tmpfsDevShmKb` | {'int': 4360} |
| `tmpfsOtherKb` | {'int': 4360} |
| `tmpfsRunKb` | {'int': 4360} |
| `tmpfsRunUserKb` | {'int': 4360} |
| `tmpfsTailnetKb` | {'int': 4360} |
| `tmpfsTotalUsedKb` | {'int': 4360} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4360} |
| `boundedLogPssKb` | {'int': 4360} |
| `boxNodeOtherPssKb` | {'int': 4360} |
| `boxSystemPssKb` | {'int': 4360} |
| `cookiePersistPssKb` | {'int': 4360} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4360} |
| `desktopOtherPssKb` | {'int': 4360} |
| `egressTunnelPssKb` | {'int': 4360} |
| `execDaemonPrimaryPssKb` | {'int': 4360} |
| `execDaemonWindowProcesses` | {'int': 4360} |
| `execDaemonWindowPssKb` | {'int': 4360} |
| `exitWatchPssKb` | {'int': 4360} |
| `kind` | {'str': 4360} |
| `memoryTuning` | {'bool': 4360} |
| `memoryWatchPssKb` | {'int': 4360} |
| `picomPssKb` | {'int': 4360} |
| `playwrightServerPssKb` | {'int': 4360} |
| `playwrightWorkerPssKb` | {'int': 4360} |
| `sandHostPssKb` | {'int': 4360} |
| `sessionSyncPssKb` | {'int': 4360} |
| `storeFusePssKb` | {'int': 4360} |
| `supervisorPssKb` | {'int': 4360} |
| `systemdJournaldPssKb` | {'int': 4360} |
| `systemdOtherPssKb` | {'int': 4360} |
| `trustAnchorsPssKb` | {'int': 4360} |
| `uaGovernorPssKb` | {'int': 4360} |
| `unrecognizedNodeProcesses` | {'int': 4360} |
| `unrecognizedNodePssKb` | {'int': 4360} |
| `unrecognizedOtherPssKb` | {'int': 4360} |
| `webBotAuthPssKb` | {'int': 4360} |
| `websockifyPssKb` | {'int': 4360} |
| `windowRouterPssKb` | {'int': 4360} |
| `x11vncPssKb` | {'int': 4360} |
| `xfcePanelPssKb` | {'int': 4360} |
| `xfwm4PssKb` | {'int': 4360} |
| `xvfbPssKb` | {'int': 4360} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 927} |
| `kind` | {'str': 927} |
| `source` | {'str': 927} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4360 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
