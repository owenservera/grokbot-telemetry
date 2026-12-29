# sandbox_telemetry_parse — 2026-12-29 16:46:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1768402 lines=2522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1141 |
| `process_role_sample` | 1141 |
| `store_fuse_start` | 232 |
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
| `chromeBrowserPssKb` | {'int': 1141} |
| `chromeGpuPssKb` | {'int': 1141} |
| `chromeOtherPssKb` | {'int': 1141} |
| `chromeProcesses` | {'int': 1141} |
| `chromeProfiles` | {'int': 1141} |
| `chromeRendererMaxPssKb` | {'int': 1141} |
| `chromeRendererPssKb` | {'int': 1141} |
| `chromeRenderers` | {'int': 1141} |
| `chromeTabs` | {'int': 1141} |
| `chromeTabsProbedProfiles` | {'int': 1141} |
| `chromeUtilityPssKb` | {'int': 1141} |
| `desktopPssKb` | {'int': 1141} |
| `hostPssKb` | {'int': 1141} |
| `initMode` | {'str': 1141} |
| `kind` | {'str': 1141} |
| `memAvailableKb` | {'int': 1141} |
| `memTotalKb` | {'int': 1141} |
| `memoryTuning` | {'bool': 1141} |
| `otherPssKb` | {'int': 1141} |
| `processes` | {'int': 1141} |
| `pssFallbackProcesses` | {'int': 1141} |
| `pssShmemKb` | {'int': 1141} |
| `shmemKb` | {'int': 1141} |
| `systemdProcesses` | {'int': 1141} |
| `systemdPssKb` | {'int': 1141} |
| `tmpfsDevShmKb` | {'int': 1141} |
| `tmpfsOtherKb` | {'int': 1141} |
| `tmpfsRunKb` | {'int': 1141} |
| `tmpfsRunUserKb` | {'int': 1141} |
| `tmpfsTailnetKb` | {'int': 1141} |
| `tmpfsTotalUsedKb` | {'int': 1141} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1141} |
| `boundedLogPssKb` | {'int': 1141} |
| `boxNodeOtherPssKb` | {'int': 1141} |
| `boxSystemPssKb` | {'int': 1141} |
| `cookiePersistPssKb` | {'int': 1141} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1141} |
| `desktopOtherPssKb` | {'int': 1141} |
| `egressTunnelPssKb` | {'int': 1141} |
| `execDaemonPrimaryPssKb` | {'int': 1141} |
| `execDaemonWindowProcesses` | {'int': 1141} |
| `execDaemonWindowPssKb` | {'int': 1141} |
| `exitWatchPssKb` | {'int': 1141} |
| `kind` | {'str': 1141} |
| `memoryTuning` | {'bool': 1141} |
| `memoryWatchPssKb` | {'int': 1141} |
| `picomPssKb` | {'int': 1141} |
| `playwrightServerPssKb` | {'int': 1141} |
| `playwrightWorkerPssKb` | {'int': 1141} |
| `sandHostPssKb` | {'int': 1141} |
| `sessionSyncPssKb` | {'int': 1141} |
| `storeFusePssKb` | {'int': 1141} |
| `supervisorPssKb` | {'int': 1141} |
| `systemdJournaldPssKb` | {'int': 1141} |
| `systemdOtherPssKb` | {'int': 1141} |
| `trustAnchorsPssKb` | {'int': 1141} |
| `uaGovernorPssKb` | {'int': 1141} |
| `unrecognizedNodeProcesses` | {'int': 1141} |
| `unrecognizedNodePssKb` | {'int': 1141} |
| `unrecognizedOtherPssKb` | {'int': 1141} |
| `webBotAuthPssKb` | {'int': 1141} |
| `websockifyPssKb` | {'int': 1141} |
| `windowRouterPssKb` | {'int': 1141} |
| `x11vncPssKb` | {'int': 1141} |
| `xfcePanelPssKb` | {'int': 1141} |
| `xfwm4PssKb` | {'int': 1141} |
| `xvfbPssKb` | {'int': 1141} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 232} |
| `kind` | {'str': 232} |
| `source` | {'str': 232} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1141 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
