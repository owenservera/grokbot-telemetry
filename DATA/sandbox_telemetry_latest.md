# sandbox_telemetry_parse — 2026-12-29 15:29:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1674174 lines=2391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1080 |
| `process_role_sample` | 1080 |
| `store_fuse_start` | 223 |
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
| `chromeBrowserPssKb` | {'int': 1080} |
| `chromeGpuPssKb` | {'int': 1080} |
| `chromeOtherPssKb` | {'int': 1080} |
| `chromeProcesses` | {'int': 1080} |
| `chromeProfiles` | {'int': 1080} |
| `chromeRendererMaxPssKb` | {'int': 1080} |
| `chromeRendererPssKb` | {'int': 1080} |
| `chromeRenderers` | {'int': 1080} |
| `chromeTabs` | {'int': 1080} |
| `chromeTabsProbedProfiles` | {'int': 1080} |
| `chromeUtilityPssKb` | {'int': 1080} |
| `desktopPssKb` | {'int': 1080} |
| `hostPssKb` | {'int': 1080} |
| `initMode` | {'str': 1080} |
| `kind` | {'str': 1080} |
| `memAvailableKb` | {'int': 1080} |
| `memTotalKb` | {'int': 1080} |
| `memoryTuning` | {'bool': 1080} |
| `otherPssKb` | {'int': 1080} |
| `processes` | {'int': 1080} |
| `pssFallbackProcesses` | {'int': 1080} |
| `pssShmemKb` | {'int': 1080} |
| `shmemKb` | {'int': 1080} |
| `systemdProcesses` | {'int': 1080} |
| `systemdPssKb` | {'int': 1080} |
| `tmpfsDevShmKb` | {'int': 1080} |
| `tmpfsOtherKb` | {'int': 1080} |
| `tmpfsRunKb` | {'int': 1080} |
| `tmpfsRunUserKb` | {'int': 1080} |
| `tmpfsTailnetKb` | {'int': 1080} |
| `tmpfsTotalUsedKb` | {'int': 1080} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1080} |
| `boundedLogPssKb` | {'int': 1080} |
| `boxNodeOtherPssKb` | {'int': 1080} |
| `boxSystemPssKb` | {'int': 1080} |
| `cookiePersistPssKb` | {'int': 1080} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1080} |
| `desktopOtherPssKb` | {'int': 1080} |
| `egressTunnelPssKb` | {'int': 1080} |
| `execDaemonPrimaryPssKb` | {'int': 1080} |
| `execDaemonWindowProcesses` | {'int': 1080} |
| `execDaemonWindowPssKb` | {'int': 1080} |
| `exitWatchPssKb` | {'int': 1080} |
| `kind` | {'str': 1080} |
| `memoryTuning` | {'bool': 1080} |
| `memoryWatchPssKb` | {'int': 1080} |
| `picomPssKb` | {'int': 1080} |
| `playwrightServerPssKb` | {'int': 1080} |
| `playwrightWorkerPssKb` | {'int': 1080} |
| `sandHostPssKb` | {'int': 1080} |
| `sessionSyncPssKb` | {'int': 1080} |
| `storeFusePssKb` | {'int': 1080} |
| `supervisorPssKb` | {'int': 1080} |
| `systemdJournaldPssKb` | {'int': 1080} |
| `systemdOtherPssKb` | {'int': 1080} |
| `trustAnchorsPssKb` | {'int': 1080} |
| `uaGovernorPssKb` | {'int': 1080} |
| `unrecognizedNodeProcesses` | {'int': 1080} |
| `unrecognizedNodePssKb` | {'int': 1080} |
| `unrecognizedOtherPssKb` | {'int': 1080} |
| `webBotAuthPssKb` | {'int': 1080} |
| `websockifyPssKb` | {'int': 1080} |
| `windowRouterPssKb` | {'int': 1080} |
| `x11vncPssKb` | {'int': 1080} |
| `xfcePanelPssKb` | {'int': 1080} |
| `xfwm4PssKb` | {'int': 1080} |
| `xvfbPssKb` | {'int': 1080} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 223} |
| `kind` | {'str': 223} |
| `source` | {'str': 223} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1080 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
