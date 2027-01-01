# sandbox_telemetry_parse — 2027-01-01 17:20:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6498682 lines=9283
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4192 |
| `process_role_sample` | 4192 |
| `store_fuse_start` | 887 |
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
| `chromeBrowserPssKb` | {'int': 4192} |
| `chromeGpuPssKb` | {'int': 4192} |
| `chromeOtherPssKb` | {'int': 4192} |
| `chromeProcesses` | {'int': 4192} |
| `chromeProfiles` | {'int': 4192} |
| `chromeRendererMaxPssKb` | {'int': 4192} |
| `chromeRendererPssKb` | {'int': 4192} |
| `chromeRenderers` | {'int': 4192} |
| `chromeTabs` | {'int': 4192} |
| `chromeTabsProbedProfiles` | {'int': 4192} |
| `chromeUtilityPssKb` | {'int': 4192} |
| `desktopPssKb` | {'int': 4192} |
| `hostPssKb` | {'int': 4192} |
| `initMode` | {'str': 4192} |
| `kind` | {'str': 4192} |
| `memAvailableKb` | {'int': 4192} |
| `memTotalKb` | {'int': 4192} |
| `memoryTuning` | {'bool': 4192} |
| `otherPssKb` | {'int': 4192} |
| `processes` | {'int': 4192} |
| `pssFallbackProcesses` | {'int': 4192} |
| `pssShmemKb` | {'int': 4192} |
| `shmemKb` | {'int': 4192} |
| `systemdProcesses` | {'int': 4192} |
| `systemdPssKb` | {'int': 4192} |
| `tmpfsDevShmKb` | {'int': 4192} |
| `tmpfsOtherKb` | {'int': 4192} |
| `tmpfsRunKb` | {'int': 4192} |
| `tmpfsRunUserKb` | {'int': 4192} |
| `tmpfsTailnetKb` | {'int': 4192} |
| `tmpfsTotalUsedKb` | {'int': 4192} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4192} |
| `boundedLogPssKb` | {'int': 4192} |
| `boxNodeOtherPssKb` | {'int': 4192} |
| `boxSystemPssKb` | {'int': 4192} |
| `cookiePersistPssKb` | {'int': 4192} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4192} |
| `desktopOtherPssKb` | {'int': 4192} |
| `egressTunnelPssKb` | {'int': 4192} |
| `execDaemonPrimaryPssKb` | {'int': 4192} |
| `execDaemonWindowProcesses` | {'int': 4192} |
| `execDaemonWindowPssKb` | {'int': 4192} |
| `exitWatchPssKb` | {'int': 4192} |
| `kind` | {'str': 4192} |
| `memoryTuning` | {'bool': 4192} |
| `memoryWatchPssKb` | {'int': 4192} |
| `picomPssKb` | {'int': 4192} |
| `playwrightServerPssKb` | {'int': 4192} |
| `playwrightWorkerPssKb` | {'int': 4192} |
| `sandHostPssKb` | {'int': 4192} |
| `sessionSyncPssKb` | {'int': 4192} |
| `storeFusePssKb` | {'int': 4192} |
| `supervisorPssKb` | {'int': 4192} |
| `systemdJournaldPssKb` | {'int': 4192} |
| `systemdOtherPssKb` | {'int': 4192} |
| `trustAnchorsPssKb` | {'int': 4192} |
| `uaGovernorPssKb` | {'int': 4192} |
| `unrecognizedNodeProcesses` | {'int': 4192} |
| `unrecognizedNodePssKb` | {'int': 4192} |
| `unrecognizedOtherPssKb` | {'int': 4192} |
| `webBotAuthPssKb` | {'int': 4192} |
| `websockifyPssKb` | {'int': 4192} |
| `windowRouterPssKb` | {'int': 4192} |
| `x11vncPssKb` | {'int': 4192} |
| `xfcePanelPssKb` | {'int': 4192} |
| `xfwm4PssKb` | {'int': 4192} |
| `xvfbPssKb` | {'int': 4192} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 887} |
| `kind` | {'str': 887} |
| `source` | {'str': 887} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4192 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
