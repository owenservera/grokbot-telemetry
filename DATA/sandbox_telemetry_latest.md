# sandbox_telemetry_parse — 2027-01-02 06:38:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7354660 lines=10508
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4744 |
| `process_role_sample` | 4744 |
| `store_fuse_start` | 1008 |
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
| `chromeBrowserPssKb` | {'int': 4744} |
| `chromeGpuPssKb` | {'int': 4744} |
| `chromeOtherPssKb` | {'int': 4744} |
| `chromeProcesses` | {'int': 4744} |
| `chromeProfiles` | {'int': 4744} |
| `chromeRendererMaxPssKb` | {'int': 4744} |
| `chromeRendererPssKb` | {'int': 4744} |
| `chromeRenderers` | {'int': 4744} |
| `chromeTabs` | {'int': 4744} |
| `chromeTabsProbedProfiles` | {'int': 4744} |
| `chromeUtilityPssKb` | {'int': 4744} |
| `desktopPssKb` | {'int': 4744} |
| `hostPssKb` | {'int': 4744} |
| `initMode` | {'str': 4744} |
| `kind` | {'str': 4744} |
| `memAvailableKb` | {'int': 4744} |
| `memTotalKb` | {'int': 4744} |
| `memoryTuning` | {'bool': 4744} |
| `otherPssKb` | {'int': 4744} |
| `processes` | {'int': 4744} |
| `pssFallbackProcesses` | {'int': 4744} |
| `pssShmemKb` | {'int': 4744} |
| `shmemKb` | {'int': 4744} |
| `systemdProcesses` | {'int': 4744} |
| `systemdPssKb` | {'int': 4744} |
| `tmpfsDevShmKb` | {'int': 4744} |
| `tmpfsOtherKb` | {'int': 4744} |
| `tmpfsRunKb` | {'int': 4744} |
| `tmpfsRunUserKb` | {'int': 4744} |
| `tmpfsTailnetKb` | {'int': 4744} |
| `tmpfsTotalUsedKb` | {'int': 4744} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4744} |
| `boundedLogPssKb` | {'int': 4744} |
| `boxNodeOtherPssKb` | {'int': 4744} |
| `boxSystemPssKb` | {'int': 4744} |
| `cookiePersistPssKb` | {'int': 4744} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4744} |
| `desktopOtherPssKb` | {'int': 4744} |
| `egressTunnelPssKb` | {'int': 4744} |
| `execDaemonPrimaryPssKb` | {'int': 4744} |
| `execDaemonWindowProcesses` | {'int': 4744} |
| `execDaemonWindowPssKb` | {'int': 4744} |
| `exitWatchPssKb` | {'int': 4744} |
| `kind` | {'str': 4744} |
| `memoryTuning` | {'bool': 4744} |
| `memoryWatchPssKb` | {'int': 4744} |
| `picomPssKb` | {'int': 4744} |
| `playwrightServerPssKb` | {'int': 4744} |
| `playwrightWorkerPssKb` | {'int': 4744} |
| `sandHostPssKb` | {'int': 4744} |
| `sessionSyncPssKb` | {'int': 4744} |
| `storeFusePssKb` | {'int': 4744} |
| `supervisorPssKb` | {'int': 4744} |
| `systemdJournaldPssKb` | {'int': 4744} |
| `systemdOtherPssKb` | {'int': 4744} |
| `trustAnchorsPssKb` | {'int': 4744} |
| `uaGovernorPssKb` | {'int': 4744} |
| `unrecognizedNodeProcesses` | {'int': 4744} |
| `unrecognizedNodePssKb` | {'int': 4744} |
| `unrecognizedOtherPssKb` | {'int': 4744} |
| `webBotAuthPssKb` | {'int': 4744} |
| `websockifyPssKb` | {'int': 4744} |
| `windowRouterPssKb` | {'int': 4744} |
| `x11vncPssKb` | {'int': 4744} |
| `xfcePanelPssKb` | {'int': 4744} |
| `xfwm4PssKb` | {'int': 4744} |
| `xvfbPssKb` | {'int': 4744} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1008} |
| `kind` | {'str': 1008} |
| `source` | {'str': 1008} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4744 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
