# sandbox_telemetry_parse — 2026-12-28 18:36:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=288954 lines=420
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 186 |
| `process_role_sample` | 186 |
| `store_fuse_start` | 40 |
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
| `chromeBrowserPssKb` | {'int': 186} |
| `chromeGpuPssKb` | {'int': 186} |
| `chromeOtherPssKb` | {'int': 186} |
| `chromeProcesses` | {'int': 186} |
| `chromeProfiles` | {'int': 186} |
| `chromeRendererMaxPssKb` | {'int': 186} |
| `chromeRendererPssKb` | {'int': 186} |
| `chromeRenderers` | {'int': 186} |
| `chromeTabs` | {'int': 186} |
| `chromeTabsProbedProfiles` | {'int': 186} |
| `chromeUtilityPssKb` | {'int': 186} |
| `desktopPssKb` | {'int': 186} |
| `hostPssKb` | {'int': 186} |
| `initMode` | {'str': 186} |
| `kind` | {'str': 186} |
| `memAvailableKb` | {'int': 186} |
| `memTotalKb` | {'int': 186} |
| `memoryTuning` | {'bool': 186} |
| `otherPssKb` | {'int': 186} |
| `processes` | {'int': 186} |
| `pssFallbackProcesses` | {'int': 186} |
| `pssShmemKb` | {'int': 186} |
| `shmemKb` | {'int': 186} |
| `systemdProcesses` | {'int': 186} |
| `systemdPssKb` | {'int': 186} |
| `tmpfsDevShmKb` | {'int': 186} |
| `tmpfsOtherKb` | {'int': 186} |
| `tmpfsRunKb` | {'int': 186} |
| `tmpfsRunUserKb` | {'int': 186} |
| `tmpfsTailnetKb` | {'int': 186} |
| `tmpfsTotalUsedKb` | {'int': 186} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 186} |
| `boundedLogPssKb` | {'int': 186} |
| `boxNodeOtherPssKb` | {'int': 186} |
| `boxSystemPssKb` | {'int': 186} |
| `cookiePersistPssKb` | {'int': 186} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 186} |
| `desktopOtherPssKb` | {'int': 186} |
| `egressTunnelPssKb` | {'int': 186} |
| `execDaemonPrimaryPssKb` | {'int': 186} |
| `execDaemonWindowProcesses` | {'int': 186} |
| `execDaemonWindowPssKb` | {'int': 186} |
| `exitWatchPssKb` | {'int': 186} |
| `kind` | {'str': 186} |
| `memoryTuning` | {'bool': 186} |
| `memoryWatchPssKb` | {'int': 186} |
| `picomPssKb` | {'int': 186} |
| `playwrightServerPssKb` | {'int': 186} |
| `playwrightWorkerPssKb` | {'int': 186} |
| `sandHostPssKb` | {'int': 186} |
| `sessionSyncPssKb` | {'int': 186} |
| `storeFusePssKb` | {'int': 186} |
| `supervisorPssKb` | {'int': 186} |
| `systemdJournaldPssKb` | {'int': 186} |
| `systemdOtherPssKb` | {'int': 186} |
| `trustAnchorsPssKb` | {'int': 186} |
| `uaGovernorPssKb` | {'int': 186} |
| `unrecognizedNodeProcesses` | {'int': 186} |
| `unrecognizedNodePssKb` | {'int': 186} |
| `unrecognizedOtherPssKb` | {'int': 186} |
| `webBotAuthPssKb` | {'int': 186} |
| `websockifyPssKb` | {'int': 186} |
| `windowRouterPssKb` | {'int': 186} |
| `x11vncPssKb` | {'int': 186} |
| `xfcePanelPssKb` | {'int': 186} |
| `xfwm4PssKb` | {'int': 186} |
| `xvfbPssKb` | {'int': 186} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 40} |
| `kind` | {'str': 40} |
| `source` | {'str': 40} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=186 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
