# sandbox_telemetry_parse — 2026-12-29 20:48:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2048297 lines=2912
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1322 |
| `process_role_sample` | 1322 |
| `store_fuse_start` | 260 |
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
| `chromeBrowserPssKb` | {'int': 1322} |
| `chromeGpuPssKb` | {'int': 1322} |
| `chromeOtherPssKb` | {'int': 1322} |
| `chromeProcesses` | {'int': 1322} |
| `chromeProfiles` | {'int': 1322} |
| `chromeRendererMaxPssKb` | {'int': 1322} |
| `chromeRendererPssKb` | {'int': 1322} |
| `chromeRenderers` | {'int': 1322} |
| `chromeTabs` | {'int': 1322} |
| `chromeTabsProbedProfiles` | {'int': 1322} |
| `chromeUtilityPssKb` | {'int': 1322} |
| `desktopPssKb` | {'int': 1322} |
| `hostPssKb` | {'int': 1322} |
| `initMode` | {'str': 1322} |
| `kind` | {'str': 1322} |
| `memAvailableKb` | {'int': 1322} |
| `memTotalKb` | {'int': 1322} |
| `memoryTuning` | {'bool': 1322} |
| `otherPssKb` | {'int': 1322} |
| `processes` | {'int': 1322} |
| `pssFallbackProcesses` | {'int': 1322} |
| `pssShmemKb` | {'int': 1322} |
| `shmemKb` | {'int': 1322} |
| `systemdProcesses` | {'int': 1322} |
| `systemdPssKb` | {'int': 1322} |
| `tmpfsDevShmKb` | {'int': 1322} |
| `tmpfsOtherKb` | {'int': 1322} |
| `tmpfsRunKb` | {'int': 1322} |
| `tmpfsRunUserKb` | {'int': 1322} |
| `tmpfsTailnetKb` | {'int': 1322} |
| `tmpfsTotalUsedKb` | {'int': 1322} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1322} |
| `boundedLogPssKb` | {'int': 1322} |
| `boxNodeOtherPssKb` | {'int': 1322} |
| `boxSystemPssKb` | {'int': 1322} |
| `cookiePersistPssKb` | {'int': 1322} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1322} |
| `desktopOtherPssKb` | {'int': 1322} |
| `egressTunnelPssKb` | {'int': 1322} |
| `execDaemonPrimaryPssKb` | {'int': 1322} |
| `execDaemonWindowProcesses` | {'int': 1322} |
| `execDaemonWindowPssKb` | {'int': 1322} |
| `exitWatchPssKb` | {'int': 1322} |
| `kind` | {'str': 1322} |
| `memoryTuning` | {'bool': 1322} |
| `memoryWatchPssKb` | {'int': 1322} |
| `picomPssKb` | {'int': 1322} |
| `playwrightServerPssKb` | {'int': 1322} |
| `playwrightWorkerPssKb` | {'int': 1322} |
| `sandHostPssKb` | {'int': 1322} |
| `sessionSyncPssKb` | {'int': 1322} |
| `storeFusePssKb` | {'int': 1322} |
| `supervisorPssKb` | {'int': 1322} |
| `systemdJournaldPssKb` | {'int': 1322} |
| `systemdOtherPssKb` | {'int': 1322} |
| `trustAnchorsPssKb` | {'int': 1322} |
| `uaGovernorPssKb` | {'int': 1322} |
| `unrecognizedNodeProcesses` | {'int': 1322} |
| `unrecognizedNodePssKb` | {'int': 1322} |
| `unrecognizedOtherPssKb` | {'int': 1322} |
| `webBotAuthPssKb` | {'int': 1322} |
| `websockifyPssKb` | {'int': 1322} |
| `windowRouterPssKb` | {'int': 1322} |
| `x11vncPssKb` | {'int': 1322} |
| `xfcePanelPssKb` | {'int': 1322} |
| `xfwm4PssKb` | {'int': 1322} |
| `xvfbPssKb` | {'int': 1322} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 260} |
| `kind` | {'str': 260} |
| `source` | {'str': 260} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1322 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
