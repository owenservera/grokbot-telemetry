# sandbox_telemetry_parse — 2026-12-30 19:52:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3566471 lines=5068
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2302 |
| `process_role_sample` | 2302 |
| `store_fuse_start` | 456 |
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
| `chromeBrowserPssKb` | {'int': 2302} |
| `chromeGpuPssKb` | {'int': 2302} |
| `chromeOtherPssKb` | {'int': 2302} |
| `chromeProcesses` | {'int': 2302} |
| `chromeProfiles` | {'int': 2302} |
| `chromeRendererMaxPssKb` | {'int': 2302} |
| `chromeRendererPssKb` | {'int': 2302} |
| `chromeRenderers` | {'int': 2302} |
| `chromeTabs` | {'int': 2302} |
| `chromeTabsProbedProfiles` | {'int': 2302} |
| `chromeUtilityPssKb` | {'int': 2302} |
| `desktopPssKb` | {'int': 2302} |
| `hostPssKb` | {'int': 2302} |
| `initMode` | {'str': 2302} |
| `kind` | {'str': 2302} |
| `memAvailableKb` | {'int': 2302} |
| `memTotalKb` | {'int': 2302} |
| `memoryTuning` | {'bool': 2302} |
| `otherPssKb` | {'int': 2302} |
| `processes` | {'int': 2302} |
| `pssFallbackProcesses` | {'int': 2302} |
| `pssShmemKb` | {'int': 2302} |
| `shmemKb` | {'int': 2302} |
| `systemdProcesses` | {'int': 2302} |
| `systemdPssKb` | {'int': 2302} |
| `tmpfsDevShmKb` | {'int': 2302} |
| `tmpfsOtherKb` | {'int': 2302} |
| `tmpfsRunKb` | {'int': 2302} |
| `tmpfsRunUserKb` | {'int': 2302} |
| `tmpfsTailnetKb` | {'int': 2302} |
| `tmpfsTotalUsedKb` | {'int': 2302} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2302} |
| `boundedLogPssKb` | {'int': 2302} |
| `boxNodeOtherPssKb` | {'int': 2302} |
| `boxSystemPssKb` | {'int': 2302} |
| `cookiePersistPssKb` | {'int': 2302} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2302} |
| `desktopOtherPssKb` | {'int': 2302} |
| `egressTunnelPssKb` | {'int': 2302} |
| `execDaemonPrimaryPssKb` | {'int': 2302} |
| `execDaemonWindowProcesses` | {'int': 2302} |
| `execDaemonWindowPssKb` | {'int': 2302} |
| `exitWatchPssKb` | {'int': 2302} |
| `kind` | {'str': 2302} |
| `memoryTuning` | {'bool': 2302} |
| `memoryWatchPssKb` | {'int': 2302} |
| `picomPssKb` | {'int': 2302} |
| `playwrightServerPssKb` | {'int': 2302} |
| `playwrightWorkerPssKb` | {'int': 2302} |
| `sandHostPssKb` | {'int': 2302} |
| `sessionSyncPssKb` | {'int': 2302} |
| `storeFusePssKb` | {'int': 2302} |
| `supervisorPssKb` | {'int': 2302} |
| `systemdJournaldPssKb` | {'int': 2302} |
| `systemdOtherPssKb` | {'int': 2302} |
| `trustAnchorsPssKb` | {'int': 2302} |
| `uaGovernorPssKb` | {'int': 2302} |
| `unrecognizedNodeProcesses` | {'int': 2302} |
| `unrecognizedNodePssKb` | {'int': 2302} |
| `unrecognizedOtherPssKb` | {'int': 2302} |
| `webBotAuthPssKb` | {'int': 2302} |
| `websockifyPssKb` | {'int': 2302} |
| `windowRouterPssKb` | {'int': 2302} |
| `x11vncPssKb` | {'int': 2302} |
| `xfcePanelPssKb` | {'int': 2302} |
| `xfwm4PssKb` | {'int': 2302} |
| `xvfbPssKb` | {'int': 2302} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 456} |
| `kind` | {'str': 456} |
| `source` | {'str': 456} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2302 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
