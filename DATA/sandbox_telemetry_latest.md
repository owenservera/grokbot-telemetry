# sandbox_telemetry_parse — 2026-12-29 19:09:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1930656 lines=2747
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1246 |
| `process_role_sample` | 1246 |
| `store_fuse_start` | 247 |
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
| `chromeBrowserPssKb` | {'int': 1246} |
| `chromeGpuPssKb` | {'int': 1246} |
| `chromeOtherPssKb` | {'int': 1246} |
| `chromeProcesses` | {'int': 1246} |
| `chromeProfiles` | {'int': 1246} |
| `chromeRendererMaxPssKb` | {'int': 1246} |
| `chromeRendererPssKb` | {'int': 1246} |
| `chromeRenderers` | {'int': 1246} |
| `chromeTabs` | {'int': 1246} |
| `chromeTabsProbedProfiles` | {'int': 1246} |
| `chromeUtilityPssKb` | {'int': 1246} |
| `desktopPssKb` | {'int': 1246} |
| `hostPssKb` | {'int': 1246} |
| `initMode` | {'str': 1246} |
| `kind` | {'str': 1246} |
| `memAvailableKb` | {'int': 1246} |
| `memTotalKb` | {'int': 1246} |
| `memoryTuning` | {'bool': 1246} |
| `otherPssKb` | {'int': 1246} |
| `processes` | {'int': 1246} |
| `pssFallbackProcesses` | {'int': 1246} |
| `pssShmemKb` | {'int': 1246} |
| `shmemKb` | {'int': 1246} |
| `systemdProcesses` | {'int': 1246} |
| `systemdPssKb` | {'int': 1246} |
| `tmpfsDevShmKb` | {'int': 1246} |
| `tmpfsOtherKb` | {'int': 1246} |
| `tmpfsRunKb` | {'int': 1246} |
| `tmpfsRunUserKb` | {'int': 1246} |
| `tmpfsTailnetKb` | {'int': 1246} |
| `tmpfsTotalUsedKb` | {'int': 1246} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1246} |
| `boundedLogPssKb` | {'int': 1246} |
| `boxNodeOtherPssKb` | {'int': 1246} |
| `boxSystemPssKb` | {'int': 1246} |
| `cookiePersistPssKb` | {'int': 1246} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1246} |
| `desktopOtherPssKb` | {'int': 1246} |
| `egressTunnelPssKb` | {'int': 1246} |
| `execDaemonPrimaryPssKb` | {'int': 1246} |
| `execDaemonWindowProcesses` | {'int': 1246} |
| `execDaemonWindowPssKb` | {'int': 1246} |
| `exitWatchPssKb` | {'int': 1246} |
| `kind` | {'str': 1246} |
| `memoryTuning` | {'bool': 1246} |
| `memoryWatchPssKb` | {'int': 1246} |
| `picomPssKb` | {'int': 1246} |
| `playwrightServerPssKb` | {'int': 1246} |
| `playwrightWorkerPssKb` | {'int': 1246} |
| `sandHostPssKb` | {'int': 1246} |
| `sessionSyncPssKb` | {'int': 1246} |
| `storeFusePssKb` | {'int': 1246} |
| `supervisorPssKb` | {'int': 1246} |
| `systemdJournaldPssKb` | {'int': 1246} |
| `systemdOtherPssKb` | {'int': 1246} |
| `trustAnchorsPssKb` | {'int': 1246} |
| `uaGovernorPssKb` | {'int': 1246} |
| `unrecognizedNodeProcesses` | {'int': 1246} |
| `unrecognizedNodePssKb` | {'int': 1246} |
| `unrecognizedOtherPssKb` | {'int': 1246} |
| `webBotAuthPssKb` | {'int': 1246} |
| `websockifyPssKb` | {'int': 1246} |
| `windowRouterPssKb` | {'int': 1246} |
| `x11vncPssKb` | {'int': 1246} |
| `xfcePanelPssKb` | {'int': 1246} |
| `xfwm4PssKb` | {'int': 1246} |
| `xvfbPssKb` | {'int': 1246} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 247} |
| `kind` | {'str': 247} |
| `source` | {'str': 247} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1246 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
