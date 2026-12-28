# sandbox_telemetry_parse — 2026-12-29 00:55:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=725810 lines=1038
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 468 |
| `process_role_sample` | 468 |
| `store_fuse_start` | 94 |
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
| `chromeBrowserPssKb` | {'int': 468} |
| `chromeGpuPssKb` | {'int': 468} |
| `chromeOtherPssKb` | {'int': 468} |
| `chromeProcesses` | {'int': 468} |
| `chromeProfiles` | {'int': 468} |
| `chromeRendererMaxPssKb` | {'int': 468} |
| `chromeRendererPssKb` | {'int': 468} |
| `chromeRenderers` | {'int': 468} |
| `chromeTabs` | {'int': 468} |
| `chromeTabsProbedProfiles` | {'int': 468} |
| `chromeUtilityPssKb` | {'int': 468} |
| `desktopPssKb` | {'int': 468} |
| `hostPssKb` | {'int': 468} |
| `initMode` | {'str': 468} |
| `kind` | {'str': 468} |
| `memAvailableKb` | {'int': 468} |
| `memTotalKb` | {'int': 468} |
| `memoryTuning` | {'bool': 468} |
| `otherPssKb` | {'int': 468} |
| `processes` | {'int': 468} |
| `pssFallbackProcesses` | {'int': 468} |
| `pssShmemKb` | {'int': 468} |
| `shmemKb` | {'int': 468} |
| `systemdProcesses` | {'int': 468} |
| `systemdPssKb` | {'int': 468} |
| `tmpfsDevShmKb` | {'int': 468} |
| `tmpfsOtherKb` | {'int': 468} |
| `tmpfsRunKb` | {'int': 468} |
| `tmpfsRunUserKb` | {'int': 468} |
| `tmpfsTailnetKb` | {'int': 468} |
| `tmpfsTotalUsedKb` | {'int': 468} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 468} |
| `boundedLogPssKb` | {'int': 468} |
| `boxNodeOtherPssKb` | {'int': 468} |
| `boxSystemPssKb` | {'int': 468} |
| `cookiePersistPssKb` | {'int': 468} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 468} |
| `desktopOtherPssKb` | {'int': 468} |
| `egressTunnelPssKb` | {'int': 468} |
| `execDaemonPrimaryPssKb` | {'int': 468} |
| `execDaemonWindowProcesses` | {'int': 468} |
| `execDaemonWindowPssKb` | {'int': 468} |
| `exitWatchPssKb` | {'int': 468} |
| `kind` | {'str': 468} |
| `memoryTuning` | {'bool': 468} |
| `memoryWatchPssKb` | {'int': 468} |
| `picomPssKb` | {'int': 468} |
| `playwrightServerPssKb` | {'int': 468} |
| `playwrightWorkerPssKb` | {'int': 468} |
| `sandHostPssKb` | {'int': 468} |
| `sessionSyncPssKb` | {'int': 468} |
| `storeFusePssKb` | {'int': 468} |
| `supervisorPssKb` | {'int': 468} |
| `systemdJournaldPssKb` | {'int': 468} |
| `systemdOtherPssKb` | {'int': 468} |
| `trustAnchorsPssKb` | {'int': 468} |
| `uaGovernorPssKb` | {'int': 468} |
| `unrecognizedNodeProcesses` | {'int': 468} |
| `unrecognizedNodePssKb` | {'int': 468} |
| `unrecognizedOtherPssKb` | {'int': 468} |
| `webBotAuthPssKb` | {'int': 468} |
| `websockifyPssKb` | {'int': 468} |
| `windowRouterPssKb` | {'int': 468} |
| `x11vncPssKb` | {'int': 468} |
| `xfcePanelPssKb` | {'int': 468} |
| `xfwm4PssKb` | {'int': 468} |
| `xvfbPssKb` | {'int': 468} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 94} |
| `kind` | {'str': 94} |
| `source` | {'str': 94} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=468 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
