# sandbox_telemetry_parse — 2026-12-28 19:42:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=360274 lines=522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 232 |
| `process_role_sample` | 232 |
| `store_fuse_start` | 50 |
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
| `chromeBrowserPssKb` | {'int': 232} |
| `chromeGpuPssKb` | {'int': 232} |
| `chromeOtherPssKb` | {'int': 232} |
| `chromeProcesses` | {'int': 232} |
| `chromeProfiles` | {'int': 232} |
| `chromeRendererMaxPssKb` | {'int': 232} |
| `chromeRendererPssKb` | {'int': 232} |
| `chromeRenderers` | {'int': 232} |
| `chromeTabs` | {'int': 232} |
| `chromeTabsProbedProfiles` | {'int': 232} |
| `chromeUtilityPssKb` | {'int': 232} |
| `desktopPssKb` | {'int': 232} |
| `hostPssKb` | {'int': 232} |
| `initMode` | {'str': 232} |
| `kind` | {'str': 232} |
| `memAvailableKb` | {'int': 232} |
| `memTotalKb` | {'int': 232} |
| `memoryTuning` | {'bool': 232} |
| `otherPssKb` | {'int': 232} |
| `processes` | {'int': 232} |
| `pssFallbackProcesses` | {'int': 232} |
| `pssShmemKb` | {'int': 232} |
| `shmemKb` | {'int': 232} |
| `systemdProcesses` | {'int': 232} |
| `systemdPssKb` | {'int': 232} |
| `tmpfsDevShmKb` | {'int': 232} |
| `tmpfsOtherKb` | {'int': 232} |
| `tmpfsRunKb` | {'int': 232} |
| `tmpfsRunUserKb` | {'int': 232} |
| `tmpfsTailnetKb` | {'int': 232} |
| `tmpfsTotalUsedKb` | {'int': 232} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 232} |
| `boundedLogPssKb` | {'int': 232} |
| `boxNodeOtherPssKb` | {'int': 232} |
| `boxSystemPssKb` | {'int': 232} |
| `cookiePersistPssKb` | {'int': 232} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 232} |
| `desktopOtherPssKb` | {'int': 232} |
| `egressTunnelPssKb` | {'int': 232} |
| `execDaemonPrimaryPssKb` | {'int': 232} |
| `execDaemonWindowProcesses` | {'int': 232} |
| `execDaemonWindowPssKb` | {'int': 232} |
| `exitWatchPssKb` | {'int': 232} |
| `kind` | {'str': 232} |
| `memoryTuning` | {'bool': 232} |
| `memoryWatchPssKb` | {'int': 232} |
| `picomPssKb` | {'int': 232} |
| `playwrightServerPssKb` | {'int': 232} |
| `playwrightWorkerPssKb` | {'int': 232} |
| `sandHostPssKb` | {'int': 232} |
| `sessionSyncPssKb` | {'int': 232} |
| `storeFusePssKb` | {'int': 232} |
| `supervisorPssKb` | {'int': 232} |
| `systemdJournaldPssKb` | {'int': 232} |
| `systemdOtherPssKb` | {'int': 232} |
| `trustAnchorsPssKb` | {'int': 232} |
| `uaGovernorPssKb` | {'int': 232} |
| `unrecognizedNodeProcesses` | {'int': 232} |
| `unrecognizedNodePssKb` | {'int': 232} |
| `unrecognizedOtherPssKb` | {'int': 232} |
| `webBotAuthPssKb` | {'int': 232} |
| `websockifyPssKb` | {'int': 232} |
| `windowRouterPssKb` | {'int': 232} |
| `x11vncPssKb` | {'int': 232} |
| `xfcePanelPssKb` | {'int': 232} |
| `xfwm4PssKb` | {'int': 232} |
| `xvfbPssKb` | {'int': 232} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 50} |
| `kind` | {'str': 50} |
| `source` | {'str': 50} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=232 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
