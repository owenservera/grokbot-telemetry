# sandbox_telemetry_parse — 2026-12-30 19:32:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3543251 lines=5035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2287 |
| `process_role_sample` | 2287 |
| `store_fuse_start` | 453 |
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
| `chromeBrowserPssKb` | {'int': 2287} |
| `chromeGpuPssKb` | {'int': 2287} |
| `chromeOtherPssKb` | {'int': 2287} |
| `chromeProcesses` | {'int': 2287} |
| `chromeProfiles` | {'int': 2287} |
| `chromeRendererMaxPssKb` | {'int': 2287} |
| `chromeRendererPssKb` | {'int': 2287} |
| `chromeRenderers` | {'int': 2287} |
| `chromeTabs` | {'int': 2287} |
| `chromeTabsProbedProfiles` | {'int': 2287} |
| `chromeUtilityPssKb` | {'int': 2287} |
| `desktopPssKb` | {'int': 2287} |
| `hostPssKb` | {'int': 2287} |
| `initMode` | {'str': 2287} |
| `kind` | {'str': 2287} |
| `memAvailableKb` | {'int': 2287} |
| `memTotalKb` | {'int': 2287} |
| `memoryTuning` | {'bool': 2287} |
| `otherPssKb` | {'int': 2287} |
| `processes` | {'int': 2287} |
| `pssFallbackProcesses` | {'int': 2287} |
| `pssShmemKb` | {'int': 2287} |
| `shmemKb` | {'int': 2287} |
| `systemdProcesses` | {'int': 2287} |
| `systemdPssKb` | {'int': 2287} |
| `tmpfsDevShmKb` | {'int': 2287} |
| `tmpfsOtherKb` | {'int': 2287} |
| `tmpfsRunKb` | {'int': 2287} |
| `tmpfsRunUserKb` | {'int': 2287} |
| `tmpfsTailnetKb` | {'int': 2287} |
| `tmpfsTotalUsedKb` | {'int': 2287} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2287} |
| `boundedLogPssKb` | {'int': 2287} |
| `boxNodeOtherPssKb` | {'int': 2287} |
| `boxSystemPssKb` | {'int': 2287} |
| `cookiePersistPssKb` | {'int': 2287} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2287} |
| `desktopOtherPssKb` | {'int': 2287} |
| `egressTunnelPssKb` | {'int': 2287} |
| `execDaemonPrimaryPssKb` | {'int': 2287} |
| `execDaemonWindowProcesses` | {'int': 2287} |
| `execDaemonWindowPssKb` | {'int': 2287} |
| `exitWatchPssKb` | {'int': 2287} |
| `kind` | {'str': 2287} |
| `memoryTuning` | {'bool': 2287} |
| `memoryWatchPssKb` | {'int': 2287} |
| `picomPssKb` | {'int': 2287} |
| `playwrightServerPssKb` | {'int': 2287} |
| `playwrightWorkerPssKb` | {'int': 2287} |
| `sandHostPssKb` | {'int': 2287} |
| `sessionSyncPssKb` | {'int': 2287} |
| `storeFusePssKb` | {'int': 2287} |
| `supervisorPssKb` | {'int': 2287} |
| `systemdJournaldPssKb` | {'int': 2287} |
| `systemdOtherPssKb` | {'int': 2287} |
| `trustAnchorsPssKb` | {'int': 2287} |
| `uaGovernorPssKb` | {'int': 2287} |
| `unrecognizedNodeProcesses` | {'int': 2287} |
| `unrecognizedNodePssKb` | {'int': 2287} |
| `unrecognizedOtherPssKb` | {'int': 2287} |
| `webBotAuthPssKb` | {'int': 2287} |
| `websockifyPssKb` | {'int': 2287} |
| `windowRouterPssKb` | {'int': 2287} |
| `x11vncPssKb` | {'int': 2287} |
| `xfcePanelPssKb` | {'int': 2287} |
| `xfwm4PssKb` | {'int': 2287} |
| `xvfbPssKb` | {'int': 2287} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 453} |
| `kind` | {'str': 453} |
| `source` | {'str': 453} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2287 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
