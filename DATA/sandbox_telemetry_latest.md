# sandbox_telemetry_parse — 2026-12-28 15:21:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=68838 lines=104
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 44 |
| `process_role_sample` | 44 |
| `store_fuse_start` | 8 |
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
| `chromeBrowserPssKb` | {'int': 44} |
| `chromeGpuPssKb` | {'int': 44} |
| `chromeOtherPssKb` | {'int': 44} |
| `chromeProcesses` | {'int': 44} |
| `chromeProfiles` | {'int': 44} |
| `chromeRendererMaxPssKb` | {'int': 44} |
| `chromeRendererPssKb` | {'int': 44} |
| `chromeRenderers` | {'int': 44} |
| `chromeTabs` | {'int': 44} |
| `chromeTabsProbedProfiles` | {'int': 44} |
| `chromeUtilityPssKb` | {'int': 44} |
| `desktopPssKb` | {'int': 44} |
| `hostPssKb` | {'int': 44} |
| `initMode` | {'str': 44} |
| `kind` | {'str': 44} |
| `memAvailableKb` | {'int': 44} |
| `memTotalKb` | {'int': 44} |
| `memoryTuning` | {'bool': 44} |
| `otherPssKb` | {'int': 44} |
| `processes` | {'int': 44} |
| `pssFallbackProcesses` | {'int': 44} |
| `pssShmemKb` | {'int': 44} |
| `shmemKb` | {'int': 44} |
| `systemdProcesses` | {'int': 44} |
| `systemdPssKb` | {'int': 44} |
| `tmpfsDevShmKb` | {'int': 44} |
| `tmpfsOtherKb` | {'int': 44} |
| `tmpfsRunKb` | {'int': 44} |
| `tmpfsRunUserKb` | {'int': 44} |
| `tmpfsTailnetKb` | {'int': 44} |
| `tmpfsTotalUsedKb` | {'int': 44} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 44} |
| `boundedLogPssKb` | {'int': 44} |
| `boxNodeOtherPssKb` | {'int': 44} |
| `boxSystemPssKb` | {'int': 44} |
| `cookiePersistPssKb` | {'int': 44} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 44} |
| `desktopOtherPssKb` | {'int': 44} |
| `egressTunnelPssKb` | {'int': 44} |
| `execDaemonPrimaryPssKb` | {'int': 44} |
| `execDaemonWindowProcesses` | {'int': 44} |
| `execDaemonWindowPssKb` | {'int': 44} |
| `exitWatchPssKb` | {'int': 44} |
| `kind` | {'str': 44} |
| `memoryTuning` | {'bool': 44} |
| `memoryWatchPssKb` | {'int': 44} |
| `picomPssKb` | {'int': 44} |
| `playwrightServerPssKb` | {'int': 44} |
| `playwrightWorkerPssKb` | {'int': 44} |
| `sandHostPssKb` | {'int': 44} |
| `sessionSyncPssKb` | {'int': 44} |
| `storeFusePssKb` | {'int': 44} |
| `supervisorPssKb` | {'int': 44} |
| `systemdJournaldPssKb` | {'int': 44} |
| `systemdOtherPssKb` | {'int': 44} |
| `trustAnchorsPssKb` | {'int': 44} |
| `uaGovernorPssKb` | {'int': 44} |
| `unrecognizedNodeProcesses` | {'int': 44} |
| `unrecognizedNodePssKb` | {'int': 44} |
| `unrecognizedOtherPssKb` | {'int': 44} |
| `webBotAuthPssKb` | {'int': 44} |
| `websockifyPssKb` | {'int': 44} |
| `windowRouterPssKb` | {'int': 44} |
| `x11vncPssKb` | {'int': 44} |
| `xfcePanelPssKb` | {'int': 44} |
| `xfwm4PssKb` | {'int': 44} |
| `xvfbPssKb` | {'int': 44} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 8} |
| `kind` | {'str': 8} |
| `source` | {'str': 8} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=44 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
