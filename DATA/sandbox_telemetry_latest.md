# sandbox_telemetry_parse — 2026-12-29 03:51:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=913771 lines=1310
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 589 |
| `process_role_sample` | 589 |
| `store_fuse_start` | 124 |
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
| `chromeBrowserPssKb` | {'int': 589} |
| `chromeGpuPssKb` | {'int': 589} |
| `chromeOtherPssKb` | {'int': 589} |
| `chromeProcesses` | {'int': 589} |
| `chromeProfiles` | {'int': 589} |
| `chromeRendererMaxPssKb` | {'int': 589} |
| `chromeRendererPssKb` | {'int': 589} |
| `chromeRenderers` | {'int': 589} |
| `chromeTabs` | {'int': 589} |
| `chromeTabsProbedProfiles` | {'int': 589} |
| `chromeUtilityPssKb` | {'int': 589} |
| `desktopPssKb` | {'int': 589} |
| `hostPssKb` | {'int': 589} |
| `initMode` | {'str': 589} |
| `kind` | {'str': 589} |
| `memAvailableKb` | {'int': 589} |
| `memTotalKb` | {'int': 589} |
| `memoryTuning` | {'bool': 589} |
| `otherPssKb` | {'int': 589} |
| `processes` | {'int': 589} |
| `pssFallbackProcesses` | {'int': 589} |
| `pssShmemKb` | {'int': 589} |
| `shmemKb` | {'int': 589} |
| `systemdProcesses` | {'int': 589} |
| `systemdPssKb` | {'int': 589} |
| `tmpfsDevShmKb` | {'int': 589} |
| `tmpfsOtherKb` | {'int': 589} |
| `tmpfsRunKb` | {'int': 589} |
| `tmpfsRunUserKb` | {'int': 589} |
| `tmpfsTailnetKb` | {'int': 589} |
| `tmpfsTotalUsedKb` | {'int': 589} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 589} |
| `boundedLogPssKb` | {'int': 589} |
| `boxNodeOtherPssKb` | {'int': 589} |
| `boxSystemPssKb` | {'int': 589} |
| `cookiePersistPssKb` | {'int': 589} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 589} |
| `desktopOtherPssKb` | {'int': 589} |
| `egressTunnelPssKb` | {'int': 589} |
| `execDaemonPrimaryPssKb` | {'int': 589} |
| `execDaemonWindowProcesses` | {'int': 589} |
| `execDaemonWindowPssKb` | {'int': 589} |
| `exitWatchPssKb` | {'int': 589} |
| `kind` | {'str': 589} |
| `memoryTuning` | {'bool': 589} |
| `memoryWatchPssKb` | {'int': 589} |
| `picomPssKb` | {'int': 589} |
| `playwrightServerPssKb` | {'int': 589} |
| `playwrightWorkerPssKb` | {'int': 589} |
| `sandHostPssKb` | {'int': 589} |
| `sessionSyncPssKb` | {'int': 589} |
| `storeFusePssKb` | {'int': 589} |
| `supervisorPssKb` | {'int': 589} |
| `systemdJournaldPssKb` | {'int': 589} |
| `systemdOtherPssKb` | {'int': 589} |
| `trustAnchorsPssKb` | {'int': 589} |
| `uaGovernorPssKb` | {'int': 589} |
| `unrecognizedNodeProcesses` | {'int': 589} |
| `unrecognizedNodePssKb` | {'int': 589} |
| `unrecognizedOtherPssKb` | {'int': 589} |
| `webBotAuthPssKb` | {'int': 589} |
| `websockifyPssKb` | {'int': 589} |
| `windowRouterPssKb` | {'int': 589} |
| `x11vncPssKb` | {'int': 589} |
| `xfcePanelPssKb` | {'int': 589} |
| `xfwm4PssKb` | {'int': 589} |
| `xvfbPssKb` | {'int': 589} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 124} |
| `kind` | {'str': 124} |
| `source` | {'str': 124} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=589 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
