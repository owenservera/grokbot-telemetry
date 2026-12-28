# sandbox_telemetry_parse — 2026-12-28 16:10:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=127502 lines=185
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 82 |
| `process_role_sample` | 82 |
| `store_fuse_start` | 13 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 82} |
| `chromeGpuPssKb` | {'int': 82} |
| `chromeOtherPssKb` | {'int': 82} |
| `chromeProcesses` | {'int': 82} |
| `chromeProfiles` | {'int': 82} |
| `chromeRendererMaxPssKb` | {'int': 82} |
| `chromeRendererPssKb` | {'int': 82} |
| `chromeRenderers` | {'int': 82} |
| `chromeTabs` | {'int': 82} |
| `chromeTabsProbedProfiles` | {'int': 82} |
| `chromeUtilityPssKb` | {'int': 82} |
| `desktopPssKb` | {'int': 82} |
| `hostPssKb` | {'int': 82} |
| `initMode` | {'str': 82} |
| `kind` | {'str': 82} |
| `memAvailableKb` | {'int': 82} |
| `memTotalKb` | {'int': 82} |
| `memoryTuning` | {'bool': 82} |
| `otherPssKb` | {'int': 82} |
| `processes` | {'int': 82} |
| `pssFallbackProcesses` | {'int': 82} |
| `pssShmemKb` | {'int': 82} |
| `shmemKb` | {'int': 82} |
| `systemdProcesses` | {'int': 82} |
| `systemdPssKb` | {'int': 82} |
| `tmpfsDevShmKb` | {'int': 82} |
| `tmpfsOtherKb` | {'int': 82} |
| `tmpfsRunKb` | {'int': 82} |
| `tmpfsRunUserKb` | {'int': 82} |
| `tmpfsTailnetKb` | {'int': 82} |
| `tmpfsTotalUsedKb` | {'int': 82} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 82} |
| `boundedLogPssKb` | {'int': 82} |
| `boxNodeOtherPssKb` | {'int': 82} |
| `boxSystemPssKb` | {'int': 82} |
| `cookiePersistPssKb` | {'int': 82} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 82} |
| `desktopOtherPssKb` | {'int': 82} |
| `egressTunnelPssKb` | {'int': 82} |
| `execDaemonPrimaryPssKb` | {'int': 82} |
| `execDaemonWindowProcesses` | {'int': 82} |
| `execDaemonWindowPssKb` | {'int': 82} |
| `exitWatchPssKb` | {'int': 82} |
| `kind` | {'str': 82} |
| `memoryTuning` | {'bool': 82} |
| `memoryWatchPssKb` | {'int': 82} |
| `picomPssKb` | {'int': 82} |
| `playwrightServerPssKb` | {'int': 82} |
| `playwrightWorkerPssKb` | {'int': 82} |
| `sandHostPssKb` | {'int': 82} |
| `sessionSyncPssKb` | {'int': 82} |
| `storeFusePssKb` | {'int': 82} |
| `supervisorPssKb` | {'int': 82} |
| `systemdJournaldPssKb` | {'int': 82} |
| `systemdOtherPssKb` | {'int': 82} |
| `trustAnchorsPssKb` | {'int': 82} |
| `uaGovernorPssKb` | {'int': 82} |
| `unrecognizedNodeProcesses` | {'int': 82} |
| `unrecognizedNodePssKb` | {'int': 82} |
| `unrecognizedOtherPssKb` | {'int': 82} |
| `webBotAuthPssKb` | {'int': 82} |
| `websockifyPssKb` | {'int': 82} |
| `windowRouterPssKb` | {'int': 82} |
| `x11vncPssKb` | {'int': 82} |
| `xfcePanelPssKb` | {'int': 82} |
| `xfwm4PssKb` | {'int': 82} |
| `xvfbPssKb` | {'int': 82} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 13} |
| `kind` | {'str': 13} |
| `source` | {'str': 13} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=82 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
