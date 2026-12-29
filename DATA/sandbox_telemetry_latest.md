# sandbox_telemetry_parse — 2026-12-29 18:41:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1895226 lines=2699
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1223 |
| `process_role_sample` | 1223 |
| `store_fuse_start` | 245 |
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
| `chromeBrowserPssKb` | {'int': 1223} |
| `chromeGpuPssKb` | {'int': 1223} |
| `chromeOtherPssKb` | {'int': 1223} |
| `chromeProcesses` | {'int': 1223} |
| `chromeProfiles` | {'int': 1223} |
| `chromeRendererMaxPssKb` | {'int': 1223} |
| `chromeRendererPssKb` | {'int': 1223} |
| `chromeRenderers` | {'int': 1223} |
| `chromeTabs` | {'int': 1223} |
| `chromeTabsProbedProfiles` | {'int': 1223} |
| `chromeUtilityPssKb` | {'int': 1223} |
| `desktopPssKb` | {'int': 1223} |
| `hostPssKb` | {'int': 1223} |
| `initMode` | {'str': 1223} |
| `kind` | {'str': 1223} |
| `memAvailableKb` | {'int': 1223} |
| `memTotalKb` | {'int': 1223} |
| `memoryTuning` | {'bool': 1223} |
| `otherPssKb` | {'int': 1223} |
| `processes` | {'int': 1223} |
| `pssFallbackProcesses` | {'int': 1223} |
| `pssShmemKb` | {'int': 1223} |
| `shmemKb` | {'int': 1223} |
| `systemdProcesses` | {'int': 1223} |
| `systemdPssKb` | {'int': 1223} |
| `tmpfsDevShmKb` | {'int': 1223} |
| `tmpfsOtherKb` | {'int': 1223} |
| `tmpfsRunKb` | {'int': 1223} |
| `tmpfsRunUserKb` | {'int': 1223} |
| `tmpfsTailnetKb` | {'int': 1223} |
| `tmpfsTotalUsedKb` | {'int': 1223} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1223} |
| `boundedLogPssKb` | {'int': 1223} |
| `boxNodeOtherPssKb` | {'int': 1223} |
| `boxSystemPssKb` | {'int': 1223} |
| `cookiePersistPssKb` | {'int': 1223} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1223} |
| `desktopOtherPssKb` | {'int': 1223} |
| `egressTunnelPssKb` | {'int': 1223} |
| `execDaemonPrimaryPssKb` | {'int': 1223} |
| `execDaemonWindowProcesses` | {'int': 1223} |
| `execDaemonWindowPssKb` | {'int': 1223} |
| `exitWatchPssKb` | {'int': 1223} |
| `kind` | {'str': 1223} |
| `memoryTuning` | {'bool': 1223} |
| `memoryWatchPssKb` | {'int': 1223} |
| `picomPssKb` | {'int': 1223} |
| `playwrightServerPssKb` | {'int': 1223} |
| `playwrightWorkerPssKb` | {'int': 1223} |
| `sandHostPssKb` | {'int': 1223} |
| `sessionSyncPssKb` | {'int': 1223} |
| `storeFusePssKb` | {'int': 1223} |
| `supervisorPssKb` | {'int': 1223} |
| `systemdJournaldPssKb` | {'int': 1223} |
| `systemdOtherPssKb` | {'int': 1223} |
| `trustAnchorsPssKb` | {'int': 1223} |
| `uaGovernorPssKb` | {'int': 1223} |
| `unrecognizedNodeProcesses` | {'int': 1223} |
| `unrecognizedNodePssKb` | {'int': 1223} |
| `unrecognizedOtherPssKb` | {'int': 1223} |
| `webBotAuthPssKb` | {'int': 1223} |
| `websockifyPssKb` | {'int': 1223} |
| `windowRouterPssKb` | {'int': 1223} |
| `x11vncPssKb` | {'int': 1223} |
| `xfcePanelPssKb` | {'int': 1223} |
| `xfwm4PssKb` | {'int': 1223} |
| `xvfbPssKb` | {'int': 1223} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1223 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
