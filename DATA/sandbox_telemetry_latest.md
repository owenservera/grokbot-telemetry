# sandbox_telemetry_parse — 2026-12-29 02:46:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=843768 lines=1207
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 544 |
| `process_role_sample` | 544 |
| `store_fuse_start` | 111 |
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
| `chromeBrowserPssKb` | {'int': 544} |
| `chromeGpuPssKb` | {'int': 544} |
| `chromeOtherPssKb` | {'int': 544} |
| `chromeProcesses` | {'int': 544} |
| `chromeProfiles` | {'int': 544} |
| `chromeRendererMaxPssKb` | {'int': 544} |
| `chromeRendererPssKb` | {'int': 544} |
| `chromeRenderers` | {'int': 544} |
| `chromeTabs` | {'int': 544} |
| `chromeTabsProbedProfiles` | {'int': 544} |
| `chromeUtilityPssKb` | {'int': 544} |
| `desktopPssKb` | {'int': 544} |
| `hostPssKb` | {'int': 544} |
| `initMode` | {'str': 544} |
| `kind` | {'str': 544} |
| `memAvailableKb` | {'int': 544} |
| `memTotalKb` | {'int': 544} |
| `memoryTuning` | {'bool': 544} |
| `otherPssKb` | {'int': 544} |
| `processes` | {'int': 544} |
| `pssFallbackProcesses` | {'int': 544} |
| `pssShmemKb` | {'int': 544} |
| `shmemKb` | {'int': 544} |
| `systemdProcesses` | {'int': 544} |
| `systemdPssKb` | {'int': 544} |
| `tmpfsDevShmKb` | {'int': 544} |
| `tmpfsOtherKb` | {'int': 544} |
| `tmpfsRunKb` | {'int': 544} |
| `tmpfsRunUserKb` | {'int': 544} |
| `tmpfsTailnetKb` | {'int': 544} |
| `tmpfsTotalUsedKb` | {'int': 544} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 544} |
| `boundedLogPssKb` | {'int': 544} |
| `boxNodeOtherPssKb` | {'int': 544} |
| `boxSystemPssKb` | {'int': 544} |
| `cookiePersistPssKb` | {'int': 544} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 544} |
| `desktopOtherPssKb` | {'int': 544} |
| `egressTunnelPssKb` | {'int': 544} |
| `execDaemonPrimaryPssKb` | {'int': 544} |
| `execDaemonWindowProcesses` | {'int': 544} |
| `execDaemonWindowPssKb` | {'int': 544} |
| `exitWatchPssKb` | {'int': 544} |
| `kind` | {'str': 544} |
| `memoryTuning` | {'bool': 544} |
| `memoryWatchPssKb` | {'int': 544} |
| `picomPssKb` | {'int': 544} |
| `playwrightServerPssKb` | {'int': 544} |
| `playwrightWorkerPssKb` | {'int': 544} |
| `sandHostPssKb` | {'int': 544} |
| `sessionSyncPssKb` | {'int': 544} |
| `storeFusePssKb` | {'int': 544} |
| `supervisorPssKb` | {'int': 544} |
| `systemdJournaldPssKb` | {'int': 544} |
| `systemdOtherPssKb` | {'int': 544} |
| `trustAnchorsPssKb` | {'int': 544} |
| `uaGovernorPssKb` | {'int': 544} |
| `unrecognizedNodeProcesses` | {'int': 544} |
| `unrecognizedNodePssKb` | {'int': 544} |
| `unrecognizedOtherPssKb` | {'int': 544} |
| `webBotAuthPssKb` | {'int': 544} |
| `websockifyPssKb` | {'int': 544} |
| `windowRouterPssKb` | {'int': 544} |
| `x11vncPssKb` | {'int': 544} |
| `xfcePanelPssKb` | {'int': 544} |
| `xfwm4PssKb` | {'int': 544} |
| `xvfbPssKb` | {'int': 544} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 111} |
| `kind` | {'str': 111} |
| `source` | {'str': 111} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=544 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
