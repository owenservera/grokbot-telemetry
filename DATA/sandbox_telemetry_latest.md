# sandbox_telemetry_parse — 2026-12-31 19:47:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5104197 lines=7280
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3293 |
| `process_role_sample` | 3293 |
| `store_fuse_start` | 682 |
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
| `chromeBrowserPssKb` | {'int': 3293} |
| `chromeGpuPssKb` | {'int': 3293} |
| `chromeOtherPssKb` | {'int': 3293} |
| `chromeProcesses` | {'int': 3293} |
| `chromeProfiles` | {'int': 3293} |
| `chromeRendererMaxPssKb` | {'int': 3293} |
| `chromeRendererPssKb` | {'int': 3293} |
| `chromeRenderers` | {'int': 3293} |
| `chromeTabs` | {'int': 3293} |
| `chromeTabsProbedProfiles` | {'int': 3293} |
| `chromeUtilityPssKb` | {'int': 3293} |
| `desktopPssKb` | {'int': 3293} |
| `hostPssKb` | {'int': 3293} |
| `initMode` | {'str': 3293} |
| `kind` | {'str': 3293} |
| `memAvailableKb` | {'int': 3293} |
| `memTotalKb` | {'int': 3293} |
| `memoryTuning` | {'bool': 3293} |
| `otherPssKb` | {'int': 3293} |
| `processes` | {'int': 3293} |
| `pssFallbackProcesses` | {'int': 3293} |
| `pssShmemKb` | {'int': 3293} |
| `shmemKb` | {'int': 3293} |
| `systemdProcesses` | {'int': 3293} |
| `systemdPssKb` | {'int': 3293} |
| `tmpfsDevShmKb` | {'int': 3293} |
| `tmpfsOtherKb` | {'int': 3293} |
| `tmpfsRunKb` | {'int': 3293} |
| `tmpfsRunUserKb` | {'int': 3293} |
| `tmpfsTailnetKb` | {'int': 3293} |
| `tmpfsTotalUsedKb` | {'int': 3293} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3293} |
| `boundedLogPssKb` | {'int': 3293} |
| `boxNodeOtherPssKb` | {'int': 3293} |
| `boxSystemPssKb` | {'int': 3293} |
| `cookiePersistPssKb` | {'int': 3293} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3293} |
| `desktopOtherPssKb` | {'int': 3293} |
| `egressTunnelPssKb` | {'int': 3293} |
| `execDaemonPrimaryPssKb` | {'int': 3293} |
| `execDaemonWindowProcesses` | {'int': 3293} |
| `execDaemonWindowPssKb` | {'int': 3293} |
| `exitWatchPssKb` | {'int': 3293} |
| `kind` | {'str': 3293} |
| `memoryTuning` | {'bool': 3293} |
| `memoryWatchPssKb` | {'int': 3293} |
| `picomPssKb` | {'int': 3293} |
| `playwrightServerPssKb` | {'int': 3293} |
| `playwrightWorkerPssKb` | {'int': 3293} |
| `sandHostPssKb` | {'int': 3293} |
| `sessionSyncPssKb` | {'int': 3293} |
| `storeFusePssKb` | {'int': 3293} |
| `supervisorPssKb` | {'int': 3293} |
| `systemdJournaldPssKb` | {'int': 3293} |
| `systemdOtherPssKb` | {'int': 3293} |
| `trustAnchorsPssKb` | {'int': 3293} |
| `uaGovernorPssKb` | {'int': 3293} |
| `unrecognizedNodeProcesses` | {'int': 3293} |
| `unrecognizedNodePssKb` | {'int': 3293} |
| `unrecognizedOtherPssKb` | {'int': 3293} |
| `webBotAuthPssKb` | {'int': 3293} |
| `websockifyPssKb` | {'int': 3293} |
| `windowRouterPssKb` | {'int': 3293} |
| `x11vncPssKb` | {'int': 3293} |
| `xfcePanelPssKb` | {'int': 3293} |
| `xfwm4PssKb` | {'int': 3293} |
| `xvfbPssKb` | {'int': 3293} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 682} |
| `kind` | {'str': 682} |
| `source` | {'str': 682} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3293 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
