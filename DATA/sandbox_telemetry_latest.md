# sandbox_telemetry_parse — 2026-12-29 01:08:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=739868 lines=1059
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 477 |
| `process_role_sample` | 477 |
| `store_fuse_start` | 97 |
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
| `chromeBrowserPssKb` | {'int': 477} |
| `chromeGpuPssKb` | {'int': 477} |
| `chromeOtherPssKb` | {'int': 477} |
| `chromeProcesses` | {'int': 477} |
| `chromeProfiles` | {'int': 477} |
| `chromeRendererMaxPssKb` | {'int': 477} |
| `chromeRendererPssKb` | {'int': 477} |
| `chromeRenderers` | {'int': 477} |
| `chromeTabs` | {'int': 477} |
| `chromeTabsProbedProfiles` | {'int': 477} |
| `chromeUtilityPssKb` | {'int': 477} |
| `desktopPssKb` | {'int': 477} |
| `hostPssKb` | {'int': 477} |
| `initMode` | {'str': 477} |
| `kind` | {'str': 477} |
| `memAvailableKb` | {'int': 477} |
| `memTotalKb` | {'int': 477} |
| `memoryTuning` | {'bool': 477} |
| `otherPssKb` | {'int': 477} |
| `processes` | {'int': 477} |
| `pssFallbackProcesses` | {'int': 477} |
| `pssShmemKb` | {'int': 477} |
| `shmemKb` | {'int': 477} |
| `systemdProcesses` | {'int': 477} |
| `systemdPssKb` | {'int': 477} |
| `tmpfsDevShmKb` | {'int': 477} |
| `tmpfsOtherKb` | {'int': 477} |
| `tmpfsRunKb` | {'int': 477} |
| `tmpfsRunUserKb` | {'int': 477} |
| `tmpfsTailnetKb` | {'int': 477} |
| `tmpfsTotalUsedKb` | {'int': 477} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 477} |
| `boundedLogPssKb` | {'int': 477} |
| `boxNodeOtherPssKb` | {'int': 477} |
| `boxSystemPssKb` | {'int': 477} |
| `cookiePersistPssKb` | {'int': 477} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 477} |
| `desktopOtherPssKb` | {'int': 477} |
| `egressTunnelPssKb` | {'int': 477} |
| `execDaemonPrimaryPssKb` | {'int': 477} |
| `execDaemonWindowProcesses` | {'int': 477} |
| `execDaemonWindowPssKb` | {'int': 477} |
| `exitWatchPssKb` | {'int': 477} |
| `kind` | {'str': 477} |
| `memoryTuning` | {'bool': 477} |
| `memoryWatchPssKb` | {'int': 477} |
| `picomPssKb` | {'int': 477} |
| `playwrightServerPssKb` | {'int': 477} |
| `playwrightWorkerPssKb` | {'int': 477} |
| `sandHostPssKb` | {'int': 477} |
| `sessionSyncPssKb` | {'int': 477} |
| `storeFusePssKb` | {'int': 477} |
| `supervisorPssKb` | {'int': 477} |
| `systemdJournaldPssKb` | {'int': 477} |
| `systemdOtherPssKb` | {'int': 477} |
| `trustAnchorsPssKb` | {'int': 477} |
| `uaGovernorPssKb` | {'int': 477} |
| `unrecognizedNodeProcesses` | {'int': 477} |
| `unrecognizedNodePssKb` | {'int': 477} |
| `unrecognizedOtherPssKb` | {'int': 477} |
| `webBotAuthPssKb` | {'int': 477} |
| `websockifyPssKb` | {'int': 477} |
| `windowRouterPssKb` | {'int': 477} |
| `x11vncPssKb` | {'int': 477} |
| `xfcePanelPssKb` | {'int': 477} |
| `xfwm4PssKb` | {'int': 477} |
| `xvfbPssKb` | {'int': 477} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 97} |
| `kind` | {'str': 97} |
| `source` | {'str': 97} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=477 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
