# sandbox_telemetry_parse — 2026-12-28 16:42:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=160151 lines=233
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 103 |
| `process_role_sample` | 103 |
| `store_fuse_start` | 19 |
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
| `chromeBrowserPssKb` | {'int': 103} |
| `chromeGpuPssKb` | {'int': 103} |
| `chromeOtherPssKb` | {'int': 103} |
| `chromeProcesses` | {'int': 103} |
| `chromeProfiles` | {'int': 103} |
| `chromeRendererMaxPssKb` | {'int': 103} |
| `chromeRendererPssKb` | {'int': 103} |
| `chromeRenderers` | {'int': 103} |
| `chromeTabs` | {'int': 103} |
| `chromeTabsProbedProfiles` | {'int': 103} |
| `chromeUtilityPssKb` | {'int': 103} |
| `desktopPssKb` | {'int': 103} |
| `hostPssKb` | {'int': 103} |
| `initMode` | {'str': 103} |
| `kind` | {'str': 103} |
| `memAvailableKb` | {'int': 103} |
| `memTotalKb` | {'int': 103} |
| `memoryTuning` | {'bool': 103} |
| `otherPssKb` | {'int': 103} |
| `processes` | {'int': 103} |
| `pssFallbackProcesses` | {'int': 103} |
| `pssShmemKb` | {'int': 103} |
| `shmemKb` | {'int': 103} |
| `systemdProcesses` | {'int': 103} |
| `systemdPssKb` | {'int': 103} |
| `tmpfsDevShmKb` | {'int': 103} |
| `tmpfsOtherKb` | {'int': 103} |
| `tmpfsRunKb` | {'int': 103} |
| `tmpfsRunUserKb` | {'int': 103} |
| `tmpfsTailnetKb` | {'int': 103} |
| `tmpfsTotalUsedKb` | {'int': 103} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 103} |
| `boundedLogPssKb` | {'int': 103} |
| `boxNodeOtherPssKb` | {'int': 103} |
| `boxSystemPssKb` | {'int': 103} |
| `cookiePersistPssKb` | {'int': 103} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 103} |
| `desktopOtherPssKb` | {'int': 103} |
| `egressTunnelPssKb` | {'int': 103} |
| `execDaemonPrimaryPssKb` | {'int': 103} |
| `execDaemonWindowProcesses` | {'int': 103} |
| `execDaemonWindowPssKb` | {'int': 103} |
| `exitWatchPssKb` | {'int': 103} |
| `kind` | {'str': 103} |
| `memoryTuning` | {'bool': 103} |
| `memoryWatchPssKb` | {'int': 103} |
| `picomPssKb` | {'int': 103} |
| `playwrightServerPssKb` | {'int': 103} |
| `playwrightWorkerPssKb` | {'int': 103} |
| `sandHostPssKb` | {'int': 103} |
| `sessionSyncPssKb` | {'int': 103} |
| `storeFusePssKb` | {'int': 103} |
| `supervisorPssKb` | {'int': 103} |
| `systemdJournaldPssKb` | {'int': 103} |
| `systemdOtherPssKb` | {'int': 103} |
| `trustAnchorsPssKb` | {'int': 103} |
| `uaGovernorPssKb` | {'int': 103} |
| `unrecognizedNodeProcesses` | {'int': 103} |
| `unrecognizedNodePssKb` | {'int': 103} |
| `unrecognizedOtherPssKb` | {'int': 103} |
| `webBotAuthPssKb` | {'int': 103} |
| `websockifyPssKb` | {'int': 103} |
| `windowRouterPssKb` | {'int': 103} |
| `x11vncPssKb` | {'int': 103} |
| `xfcePanelPssKb` | {'int': 103} |
| `xfwm4PssKb` | {'int': 103} |
| `xvfbPssKb` | {'int': 103} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 19} |
| `kind` | {'str': 19} |
| `source` | {'str': 19} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=103 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
