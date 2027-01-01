# sandbox_telemetry_parse — 2027-01-01 21:11:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6739371 lines=9632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4347 |
| `process_role_sample` | 4347 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4347} |
| `chromeGpuPssKb` | {'int': 4347} |
| `chromeOtherPssKb` | {'int': 4347} |
| `chromeProcesses` | {'int': 4347} |
| `chromeProfiles` | {'int': 4347} |
| `chromeRendererMaxPssKb` | {'int': 4347} |
| `chromeRendererPssKb` | {'int': 4347} |
| `chromeRenderers` | {'int': 4347} |
| `chromeTabs` | {'int': 4347} |
| `chromeTabsProbedProfiles` | {'int': 4347} |
| `chromeUtilityPssKb` | {'int': 4347} |
| `desktopPssKb` | {'int': 4347} |
| `hostPssKb` | {'int': 4347} |
| `initMode` | {'str': 4347} |
| `kind` | {'str': 4347} |
| `memAvailableKb` | {'int': 4347} |
| `memTotalKb` | {'int': 4347} |
| `memoryTuning` | {'bool': 4347} |
| `otherPssKb` | {'int': 4347} |
| `processes` | {'int': 4347} |
| `pssFallbackProcesses` | {'int': 4347} |
| `pssShmemKb` | {'int': 4347} |
| `shmemKb` | {'int': 4347} |
| `systemdProcesses` | {'int': 4347} |
| `systemdPssKb` | {'int': 4347} |
| `tmpfsDevShmKb` | {'int': 4347} |
| `tmpfsOtherKb` | {'int': 4347} |
| `tmpfsRunKb` | {'int': 4347} |
| `tmpfsRunUserKb` | {'int': 4347} |
| `tmpfsTailnetKb` | {'int': 4347} |
| `tmpfsTotalUsedKb` | {'int': 4347} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4347} |
| `boundedLogPssKb` | {'int': 4347} |
| `boxNodeOtherPssKb` | {'int': 4347} |
| `boxSystemPssKb` | {'int': 4347} |
| `cookiePersistPssKb` | {'int': 4347} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4347} |
| `desktopOtherPssKb` | {'int': 4347} |
| `egressTunnelPssKb` | {'int': 4347} |
| `execDaemonPrimaryPssKb` | {'int': 4347} |
| `execDaemonWindowProcesses` | {'int': 4347} |
| `execDaemonWindowPssKb` | {'int': 4347} |
| `exitWatchPssKb` | {'int': 4347} |
| `kind` | {'str': 4347} |
| `memoryTuning` | {'bool': 4347} |
| `memoryWatchPssKb` | {'int': 4347} |
| `picomPssKb` | {'int': 4347} |
| `playwrightServerPssKb` | {'int': 4347} |
| `playwrightWorkerPssKb` | {'int': 4347} |
| `sandHostPssKb` | {'int': 4347} |
| `sessionSyncPssKb` | {'int': 4347} |
| `storeFusePssKb` | {'int': 4347} |
| `supervisorPssKb` | {'int': 4347} |
| `systemdJournaldPssKb` | {'int': 4347} |
| `systemdOtherPssKb` | {'int': 4347} |
| `trustAnchorsPssKb` | {'int': 4347} |
| `uaGovernorPssKb` | {'int': 4347} |
| `unrecognizedNodeProcesses` | {'int': 4347} |
| `unrecognizedNodePssKb` | {'int': 4347} |
| `unrecognizedOtherPssKb` | {'int': 4347} |
| `webBotAuthPssKb` | {'int': 4347} |
| `websockifyPssKb` | {'int': 4347} |
| `windowRouterPssKb` | {'int': 4347} |
| `x11vncPssKb` | {'int': 4347} |
| `xfcePanelPssKb` | {'int': 4347} |
| `xfwm4PssKb` | {'int': 4347} |
| `xvfbPssKb` | {'int': 4347} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4347 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
