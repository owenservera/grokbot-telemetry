# sandbox_telemetry_parse — 2026-12-30 22:18:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3740192 lines=5316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2414 |
| `process_role_sample` | 2414 |
| `store_fuse_start` | 476 |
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
| `chromeBrowserPssKb` | {'int': 2414} |
| `chromeGpuPssKb` | {'int': 2414} |
| `chromeOtherPssKb` | {'int': 2414} |
| `chromeProcesses` | {'int': 2414} |
| `chromeProfiles` | {'int': 2414} |
| `chromeRendererMaxPssKb` | {'int': 2414} |
| `chromeRendererPssKb` | {'int': 2414} |
| `chromeRenderers` | {'int': 2414} |
| `chromeTabs` | {'int': 2414} |
| `chromeTabsProbedProfiles` | {'int': 2414} |
| `chromeUtilityPssKb` | {'int': 2414} |
| `desktopPssKb` | {'int': 2414} |
| `hostPssKb` | {'int': 2414} |
| `initMode` | {'str': 2414} |
| `kind` | {'str': 2414} |
| `memAvailableKb` | {'int': 2414} |
| `memTotalKb` | {'int': 2414} |
| `memoryTuning` | {'bool': 2414} |
| `otherPssKb` | {'int': 2414} |
| `processes` | {'int': 2414} |
| `pssFallbackProcesses` | {'int': 2414} |
| `pssShmemKb` | {'int': 2414} |
| `shmemKb` | {'int': 2414} |
| `systemdProcesses` | {'int': 2414} |
| `systemdPssKb` | {'int': 2414} |
| `tmpfsDevShmKb` | {'int': 2414} |
| `tmpfsOtherKb` | {'int': 2414} |
| `tmpfsRunKb` | {'int': 2414} |
| `tmpfsRunUserKb` | {'int': 2414} |
| `tmpfsTailnetKb` | {'int': 2414} |
| `tmpfsTotalUsedKb` | {'int': 2414} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2414} |
| `boundedLogPssKb` | {'int': 2414} |
| `boxNodeOtherPssKb` | {'int': 2414} |
| `boxSystemPssKb` | {'int': 2414} |
| `cookiePersistPssKb` | {'int': 2414} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2414} |
| `desktopOtherPssKb` | {'int': 2414} |
| `egressTunnelPssKb` | {'int': 2414} |
| `execDaemonPrimaryPssKb` | {'int': 2414} |
| `execDaemonWindowProcesses` | {'int': 2414} |
| `execDaemonWindowPssKb` | {'int': 2414} |
| `exitWatchPssKb` | {'int': 2414} |
| `kind` | {'str': 2414} |
| `memoryTuning` | {'bool': 2414} |
| `memoryWatchPssKb` | {'int': 2414} |
| `picomPssKb` | {'int': 2414} |
| `playwrightServerPssKb` | {'int': 2414} |
| `playwrightWorkerPssKb` | {'int': 2414} |
| `sandHostPssKb` | {'int': 2414} |
| `sessionSyncPssKb` | {'int': 2414} |
| `storeFusePssKb` | {'int': 2414} |
| `supervisorPssKb` | {'int': 2414} |
| `systemdJournaldPssKb` | {'int': 2414} |
| `systemdOtherPssKb` | {'int': 2414} |
| `trustAnchorsPssKb` | {'int': 2414} |
| `uaGovernorPssKb` | {'int': 2414} |
| `unrecognizedNodeProcesses` | {'int': 2414} |
| `unrecognizedNodePssKb` | {'int': 2414} |
| `unrecognizedOtherPssKb` | {'int': 2414} |
| `webBotAuthPssKb` | {'int': 2414} |
| `websockifyPssKb` | {'int': 2414} |
| `windowRouterPssKb` | {'int': 2414} |
| `x11vncPssKb` | {'int': 2414} |
| `xfcePanelPssKb` | {'int': 2414} |
| `xfwm4PssKb` | {'int': 2414} |
| `xvfbPssKb` | {'int': 2414} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 476} |
| `kind` | {'str': 476} |
| `source` | {'str': 476} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2414 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
