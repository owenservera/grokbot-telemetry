# sandbox_telemetry_parse — 2026-12-31 14:20:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4774471 lines=6796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3081 |
| `process_role_sample` | 3081 |
| `store_fuse_start` | 622 |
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
| `chromeBrowserPssKb` | {'int': 3081} |
| `chromeGpuPssKb` | {'int': 3081} |
| `chromeOtherPssKb` | {'int': 3081} |
| `chromeProcesses` | {'int': 3081} |
| `chromeProfiles` | {'int': 3081} |
| `chromeRendererMaxPssKb` | {'int': 3081} |
| `chromeRendererPssKb` | {'int': 3081} |
| `chromeRenderers` | {'int': 3081} |
| `chromeTabs` | {'int': 3081} |
| `chromeTabsProbedProfiles` | {'int': 3081} |
| `chromeUtilityPssKb` | {'int': 3081} |
| `desktopPssKb` | {'int': 3081} |
| `hostPssKb` | {'int': 3081} |
| `initMode` | {'str': 3081} |
| `kind` | {'str': 3081} |
| `memAvailableKb` | {'int': 3081} |
| `memTotalKb` | {'int': 3081} |
| `memoryTuning` | {'bool': 3081} |
| `otherPssKb` | {'int': 3081} |
| `processes` | {'int': 3081} |
| `pssFallbackProcesses` | {'int': 3081} |
| `pssShmemKb` | {'int': 3081} |
| `shmemKb` | {'int': 3081} |
| `systemdProcesses` | {'int': 3081} |
| `systemdPssKb` | {'int': 3081} |
| `tmpfsDevShmKb` | {'int': 3081} |
| `tmpfsOtherKb` | {'int': 3081} |
| `tmpfsRunKb` | {'int': 3081} |
| `tmpfsRunUserKb` | {'int': 3081} |
| `tmpfsTailnetKb` | {'int': 3081} |
| `tmpfsTotalUsedKb` | {'int': 3081} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3081} |
| `boundedLogPssKb` | {'int': 3081} |
| `boxNodeOtherPssKb` | {'int': 3081} |
| `boxSystemPssKb` | {'int': 3081} |
| `cookiePersistPssKb` | {'int': 3081} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3081} |
| `desktopOtherPssKb` | {'int': 3081} |
| `egressTunnelPssKb` | {'int': 3081} |
| `execDaemonPrimaryPssKb` | {'int': 3081} |
| `execDaemonWindowProcesses` | {'int': 3081} |
| `execDaemonWindowPssKb` | {'int': 3081} |
| `exitWatchPssKb` | {'int': 3081} |
| `kind` | {'str': 3081} |
| `memoryTuning` | {'bool': 3081} |
| `memoryWatchPssKb` | {'int': 3081} |
| `picomPssKb` | {'int': 3081} |
| `playwrightServerPssKb` | {'int': 3081} |
| `playwrightWorkerPssKb` | {'int': 3081} |
| `sandHostPssKb` | {'int': 3081} |
| `sessionSyncPssKb` | {'int': 3081} |
| `storeFusePssKb` | {'int': 3081} |
| `supervisorPssKb` | {'int': 3081} |
| `systemdJournaldPssKb` | {'int': 3081} |
| `systemdOtherPssKb` | {'int': 3081} |
| `trustAnchorsPssKb` | {'int': 3081} |
| `uaGovernorPssKb` | {'int': 3081} |
| `unrecognizedNodeProcesses` | {'int': 3081} |
| `unrecognizedNodePssKb` | {'int': 3081} |
| `unrecognizedOtherPssKb` | {'int': 3081} |
| `webBotAuthPssKb` | {'int': 3081} |
| `websockifyPssKb` | {'int': 3081} |
| `windowRouterPssKb` | {'int': 3081} |
| `x11vncPssKb` | {'int': 3081} |
| `xfcePanelPssKb` | {'int': 3081} |
| `xfwm4PssKb` | {'int': 3081} |
| `xvfbPssKb` | {'int': 3081} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 622} |
| `kind` | {'str': 622} |
| `source` | {'str': 622} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3081 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
