# sandbox_telemetry_parse — 2026-12-28 20:32:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=419118 lines=605
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 270 |
| `process_role_sample` | 270 |
| `store_fuse_start` | 57 |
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
| `chromeBrowserPssKb` | {'int': 270} |
| `chromeGpuPssKb` | {'int': 270} |
| `chromeOtherPssKb` | {'int': 270} |
| `chromeProcesses` | {'int': 270} |
| `chromeProfiles` | {'int': 270} |
| `chromeRendererMaxPssKb` | {'int': 270} |
| `chromeRendererPssKb` | {'int': 270} |
| `chromeRenderers` | {'int': 270} |
| `chromeTabs` | {'int': 270} |
| `chromeTabsProbedProfiles` | {'int': 270} |
| `chromeUtilityPssKb` | {'int': 270} |
| `desktopPssKb` | {'int': 270} |
| `hostPssKb` | {'int': 270} |
| `initMode` | {'str': 270} |
| `kind` | {'str': 270} |
| `memAvailableKb` | {'int': 270} |
| `memTotalKb` | {'int': 270} |
| `memoryTuning` | {'bool': 270} |
| `otherPssKb` | {'int': 270} |
| `processes` | {'int': 270} |
| `pssFallbackProcesses` | {'int': 270} |
| `pssShmemKb` | {'int': 270} |
| `shmemKb` | {'int': 270} |
| `systemdProcesses` | {'int': 270} |
| `systemdPssKb` | {'int': 270} |
| `tmpfsDevShmKb` | {'int': 270} |
| `tmpfsOtherKb` | {'int': 270} |
| `tmpfsRunKb` | {'int': 270} |
| `tmpfsRunUserKb` | {'int': 270} |
| `tmpfsTailnetKb` | {'int': 270} |
| `tmpfsTotalUsedKb` | {'int': 270} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 270} |
| `boundedLogPssKb` | {'int': 270} |
| `boxNodeOtherPssKb` | {'int': 270} |
| `boxSystemPssKb` | {'int': 270} |
| `cookiePersistPssKb` | {'int': 270} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 270} |
| `desktopOtherPssKb` | {'int': 270} |
| `egressTunnelPssKb` | {'int': 270} |
| `execDaemonPrimaryPssKb` | {'int': 270} |
| `execDaemonWindowProcesses` | {'int': 270} |
| `execDaemonWindowPssKb` | {'int': 270} |
| `exitWatchPssKb` | {'int': 270} |
| `kind` | {'str': 270} |
| `memoryTuning` | {'bool': 270} |
| `memoryWatchPssKb` | {'int': 270} |
| `picomPssKb` | {'int': 270} |
| `playwrightServerPssKb` | {'int': 270} |
| `playwrightWorkerPssKb` | {'int': 270} |
| `sandHostPssKb` | {'int': 270} |
| `sessionSyncPssKb` | {'int': 270} |
| `storeFusePssKb` | {'int': 270} |
| `supervisorPssKb` | {'int': 270} |
| `systemdJournaldPssKb` | {'int': 270} |
| `systemdOtherPssKb` | {'int': 270} |
| `trustAnchorsPssKb` | {'int': 270} |
| `uaGovernorPssKb` | {'int': 270} |
| `unrecognizedNodeProcesses` | {'int': 270} |
| `unrecognizedNodePssKb` | {'int': 270} |
| `unrecognizedOtherPssKb` | {'int': 270} |
| `webBotAuthPssKb` | {'int': 270} |
| `websockifyPssKb` | {'int': 270} |
| `windowRouterPssKb` | {'int': 270} |
| `x11vncPssKb` | {'int': 270} |
| `xfcePanelPssKb` | {'int': 270} |
| `xfwm4PssKb` | {'int': 270} |
| `xvfbPssKb` | {'int': 270} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 57} |
| `kind` | {'str': 57} |
| `source` | {'str': 57} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=270 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
