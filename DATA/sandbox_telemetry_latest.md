# sandbox_telemetry_parse — 2027-01-01 19:22:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6615424 lines=9456
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4267 |
| `process_role_sample` | 4267 |
| `store_fuse_start` | 910 |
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
| `chromeBrowserPssKb` | {'int': 4267} |
| `chromeGpuPssKb` | {'int': 4267} |
| `chromeOtherPssKb` | {'int': 4267} |
| `chromeProcesses` | {'int': 4267} |
| `chromeProfiles` | {'int': 4267} |
| `chromeRendererMaxPssKb` | {'int': 4267} |
| `chromeRendererPssKb` | {'int': 4267} |
| `chromeRenderers` | {'int': 4267} |
| `chromeTabs` | {'int': 4267} |
| `chromeTabsProbedProfiles` | {'int': 4267} |
| `chromeUtilityPssKb` | {'int': 4267} |
| `desktopPssKb` | {'int': 4267} |
| `hostPssKb` | {'int': 4267} |
| `initMode` | {'str': 4267} |
| `kind` | {'str': 4267} |
| `memAvailableKb` | {'int': 4267} |
| `memTotalKb` | {'int': 4267} |
| `memoryTuning` | {'bool': 4267} |
| `otherPssKb` | {'int': 4267} |
| `processes` | {'int': 4267} |
| `pssFallbackProcesses` | {'int': 4267} |
| `pssShmemKb` | {'int': 4267} |
| `shmemKb` | {'int': 4267} |
| `systemdProcesses` | {'int': 4267} |
| `systemdPssKb` | {'int': 4267} |
| `tmpfsDevShmKb` | {'int': 4267} |
| `tmpfsOtherKb` | {'int': 4267} |
| `tmpfsRunKb` | {'int': 4267} |
| `tmpfsRunUserKb` | {'int': 4267} |
| `tmpfsTailnetKb` | {'int': 4267} |
| `tmpfsTotalUsedKb` | {'int': 4267} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4267} |
| `boundedLogPssKb` | {'int': 4267} |
| `boxNodeOtherPssKb` | {'int': 4267} |
| `boxSystemPssKb` | {'int': 4267} |
| `cookiePersistPssKb` | {'int': 4267} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4267} |
| `desktopOtherPssKb` | {'int': 4267} |
| `egressTunnelPssKb` | {'int': 4267} |
| `execDaemonPrimaryPssKb` | {'int': 4267} |
| `execDaemonWindowProcesses` | {'int': 4267} |
| `execDaemonWindowPssKb` | {'int': 4267} |
| `exitWatchPssKb` | {'int': 4267} |
| `kind` | {'str': 4267} |
| `memoryTuning` | {'bool': 4267} |
| `memoryWatchPssKb` | {'int': 4267} |
| `picomPssKb` | {'int': 4267} |
| `playwrightServerPssKb` | {'int': 4267} |
| `playwrightWorkerPssKb` | {'int': 4267} |
| `sandHostPssKb` | {'int': 4267} |
| `sessionSyncPssKb` | {'int': 4267} |
| `storeFusePssKb` | {'int': 4267} |
| `supervisorPssKb` | {'int': 4267} |
| `systemdJournaldPssKb` | {'int': 4267} |
| `systemdOtherPssKb` | {'int': 4267} |
| `trustAnchorsPssKb` | {'int': 4267} |
| `uaGovernorPssKb` | {'int': 4267} |
| `unrecognizedNodeProcesses` | {'int': 4267} |
| `unrecognizedNodePssKb` | {'int': 4267} |
| `unrecognizedOtherPssKb` | {'int': 4267} |
| `webBotAuthPssKb` | {'int': 4267} |
| `websockifyPssKb` | {'int': 4267} |
| `windowRouterPssKb` | {'int': 4267} |
| `x11vncPssKb` | {'int': 4267} |
| `xfcePanelPssKb` | {'int': 4267} |
| `xfwm4PssKb` | {'int': 4267} |
| `xvfbPssKb` | {'int': 4267} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 910} |
| `kind` | {'str': 910} |
| `source` | {'str': 910} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4267 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
