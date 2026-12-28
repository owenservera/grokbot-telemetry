# sandbox_telemetry_parse — 2026-12-29 00:00:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=660871 lines=949
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 426 |
| `process_role_sample` | 426 |
| `store_fuse_start` | 89 |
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
| `chromeBrowserPssKb` | {'int': 426} |
| `chromeGpuPssKb` | {'int': 426} |
| `chromeOtherPssKb` | {'int': 426} |
| `chromeProcesses` | {'int': 426} |
| `chromeProfiles` | {'int': 426} |
| `chromeRendererMaxPssKb` | {'int': 426} |
| `chromeRendererPssKb` | {'int': 426} |
| `chromeRenderers` | {'int': 426} |
| `chromeTabs` | {'int': 426} |
| `chromeTabsProbedProfiles` | {'int': 426} |
| `chromeUtilityPssKb` | {'int': 426} |
| `desktopPssKb` | {'int': 426} |
| `hostPssKb` | {'int': 426} |
| `initMode` | {'str': 426} |
| `kind` | {'str': 426} |
| `memAvailableKb` | {'int': 426} |
| `memTotalKb` | {'int': 426} |
| `memoryTuning` | {'bool': 426} |
| `otherPssKb` | {'int': 426} |
| `processes` | {'int': 426} |
| `pssFallbackProcesses` | {'int': 426} |
| `pssShmemKb` | {'int': 426} |
| `shmemKb` | {'int': 426} |
| `systemdProcesses` | {'int': 426} |
| `systemdPssKb` | {'int': 426} |
| `tmpfsDevShmKb` | {'int': 426} |
| `tmpfsOtherKb` | {'int': 426} |
| `tmpfsRunKb` | {'int': 426} |
| `tmpfsRunUserKb` | {'int': 426} |
| `tmpfsTailnetKb` | {'int': 426} |
| `tmpfsTotalUsedKb` | {'int': 426} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 426} |
| `boundedLogPssKb` | {'int': 426} |
| `boxNodeOtherPssKb` | {'int': 426} |
| `boxSystemPssKb` | {'int': 426} |
| `cookiePersistPssKb` | {'int': 426} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 426} |
| `desktopOtherPssKb` | {'int': 426} |
| `egressTunnelPssKb` | {'int': 426} |
| `execDaemonPrimaryPssKb` | {'int': 426} |
| `execDaemonWindowProcesses` | {'int': 426} |
| `execDaemonWindowPssKb` | {'int': 426} |
| `exitWatchPssKb` | {'int': 426} |
| `kind` | {'str': 426} |
| `memoryTuning` | {'bool': 426} |
| `memoryWatchPssKb` | {'int': 426} |
| `picomPssKb` | {'int': 426} |
| `playwrightServerPssKb` | {'int': 426} |
| `playwrightWorkerPssKb` | {'int': 426} |
| `sandHostPssKb` | {'int': 426} |
| `sessionSyncPssKb` | {'int': 426} |
| `storeFusePssKb` | {'int': 426} |
| `supervisorPssKb` | {'int': 426} |
| `systemdJournaldPssKb` | {'int': 426} |
| `systemdOtherPssKb` | {'int': 426} |
| `trustAnchorsPssKb` | {'int': 426} |
| `uaGovernorPssKb` | {'int': 426} |
| `unrecognizedNodeProcesses` | {'int': 426} |
| `unrecognizedNodePssKb` | {'int': 426} |
| `unrecognizedOtherPssKb` | {'int': 426} |
| `webBotAuthPssKb` | {'int': 426} |
| `websockifyPssKb` | {'int': 426} |
| `windowRouterPssKb` | {'int': 426} |
| `x11vncPssKb` | {'int': 426} |
| `xfcePanelPssKb` | {'int': 426} |
| `xfwm4PssKb` | {'int': 426} |
| `xvfbPssKb` | {'int': 426} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 89} |
| `kind` | {'str': 89} |
| `source` | {'str': 89} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=426 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
