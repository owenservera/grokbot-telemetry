# sandbox_telemetry_parse — 2026-12-31 10:56:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4552605 lines=6477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2938 |
| `process_role_sample` | 2938 |
| `store_fuse_start` | 589 |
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
| `chromeBrowserPssKb` | {'int': 2938} |
| `chromeGpuPssKb` | {'int': 2938} |
| `chromeOtherPssKb` | {'int': 2938} |
| `chromeProcesses` | {'int': 2938} |
| `chromeProfiles` | {'int': 2938} |
| `chromeRendererMaxPssKb` | {'int': 2938} |
| `chromeRendererPssKb` | {'int': 2938} |
| `chromeRenderers` | {'int': 2938} |
| `chromeTabs` | {'int': 2938} |
| `chromeTabsProbedProfiles` | {'int': 2938} |
| `chromeUtilityPssKb` | {'int': 2938} |
| `desktopPssKb` | {'int': 2938} |
| `hostPssKb` | {'int': 2938} |
| `initMode` | {'str': 2938} |
| `kind` | {'str': 2938} |
| `memAvailableKb` | {'int': 2938} |
| `memTotalKb` | {'int': 2938} |
| `memoryTuning` | {'bool': 2938} |
| `otherPssKb` | {'int': 2938} |
| `processes` | {'int': 2938} |
| `pssFallbackProcesses` | {'int': 2938} |
| `pssShmemKb` | {'int': 2938} |
| `shmemKb` | {'int': 2938} |
| `systemdProcesses` | {'int': 2938} |
| `systemdPssKb` | {'int': 2938} |
| `tmpfsDevShmKb` | {'int': 2938} |
| `tmpfsOtherKb` | {'int': 2938} |
| `tmpfsRunKb` | {'int': 2938} |
| `tmpfsRunUserKb` | {'int': 2938} |
| `tmpfsTailnetKb` | {'int': 2938} |
| `tmpfsTotalUsedKb` | {'int': 2938} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2938} |
| `boundedLogPssKb` | {'int': 2938} |
| `boxNodeOtherPssKb` | {'int': 2938} |
| `boxSystemPssKb` | {'int': 2938} |
| `cookiePersistPssKb` | {'int': 2938} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2938} |
| `desktopOtherPssKb` | {'int': 2938} |
| `egressTunnelPssKb` | {'int': 2938} |
| `execDaemonPrimaryPssKb` | {'int': 2938} |
| `execDaemonWindowProcesses` | {'int': 2938} |
| `execDaemonWindowPssKb` | {'int': 2938} |
| `exitWatchPssKb` | {'int': 2938} |
| `kind` | {'str': 2938} |
| `memoryTuning` | {'bool': 2938} |
| `memoryWatchPssKb` | {'int': 2938} |
| `picomPssKb` | {'int': 2938} |
| `playwrightServerPssKb` | {'int': 2938} |
| `playwrightWorkerPssKb` | {'int': 2938} |
| `sandHostPssKb` | {'int': 2938} |
| `sessionSyncPssKb` | {'int': 2938} |
| `storeFusePssKb` | {'int': 2938} |
| `supervisorPssKb` | {'int': 2938} |
| `systemdJournaldPssKb` | {'int': 2938} |
| `systemdOtherPssKb` | {'int': 2938} |
| `trustAnchorsPssKb` | {'int': 2938} |
| `uaGovernorPssKb` | {'int': 2938} |
| `unrecognizedNodeProcesses` | {'int': 2938} |
| `unrecognizedNodePssKb` | {'int': 2938} |
| `unrecognizedOtherPssKb` | {'int': 2938} |
| `webBotAuthPssKb` | {'int': 2938} |
| `websockifyPssKb` | {'int': 2938} |
| `windowRouterPssKb` | {'int': 2938} |
| `x11vncPssKb` | {'int': 2938} |
| `xfcePanelPssKb` | {'int': 2938} |
| `xfwm4PssKb` | {'int': 2938} |
| `xvfbPssKb` | {'int': 2938} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 589} |
| `kind` | {'str': 589} |
| `source` | {'str': 589} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2938 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
