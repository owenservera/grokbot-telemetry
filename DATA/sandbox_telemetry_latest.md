# sandbox_telemetry_parse — 2026-12-28 14:40:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=29907 lines=47
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 19 |
| `process_role_sample` | 19 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |
| `store_fuse_start` | 1 |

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
| `chromeBrowserPssKb` | {'int': 19} |
| `chromeGpuPssKb` | {'int': 19} |
| `chromeOtherPssKb` | {'int': 19} |
| `chromeProcesses` | {'int': 19} |
| `chromeProfiles` | {'int': 19} |
| `chromeRendererMaxPssKb` | {'int': 19} |
| `chromeRendererPssKb` | {'int': 19} |
| `chromeRenderers` | {'int': 19} |
| `chromeTabs` | {'int': 19} |
| `chromeTabsProbedProfiles` | {'int': 19} |
| `chromeUtilityPssKb` | {'int': 19} |
| `desktopPssKb` | {'int': 19} |
| `hostPssKb` | {'int': 19} |
| `initMode` | {'str': 19} |
| `kind` | {'str': 19} |
| `memAvailableKb` | {'int': 19} |
| `memTotalKb` | {'int': 19} |
| `memoryTuning` | {'bool': 19} |
| `otherPssKb` | {'int': 19} |
| `processes` | {'int': 19} |
| `pssFallbackProcesses` | {'int': 19} |
| `pssShmemKb` | {'int': 19} |
| `shmemKb` | {'int': 19} |
| `systemdProcesses` | {'int': 19} |
| `systemdPssKb` | {'int': 19} |
| `tmpfsDevShmKb` | {'int': 19} |
| `tmpfsOtherKb` | {'int': 19} |
| `tmpfsRunKb` | {'int': 19} |
| `tmpfsRunUserKb` | {'int': 19} |
| `tmpfsTailnetKb` | {'int': 19} |
| `tmpfsTotalUsedKb` | {'int': 19} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 19} |
| `boundedLogPssKb` | {'int': 19} |
| `boxNodeOtherPssKb` | {'int': 19} |
| `boxSystemPssKb` | {'int': 19} |
| `cookiePersistPssKb` | {'int': 19} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 19} |
| `desktopOtherPssKb` | {'int': 19} |
| `egressTunnelPssKb` | {'int': 19} |
| `execDaemonPrimaryPssKb` | {'int': 19} |
| `execDaemonWindowProcesses` | {'int': 19} |
| `execDaemonWindowPssKb` | {'int': 19} |
| `exitWatchPssKb` | {'int': 19} |
| `kind` | {'str': 19} |
| `memoryTuning` | {'bool': 19} |
| `memoryWatchPssKb` | {'int': 19} |
| `picomPssKb` | {'int': 19} |
| `playwrightServerPssKb` | {'int': 19} |
| `playwrightWorkerPssKb` | {'int': 19} |
| `sandHostPssKb` | {'int': 19} |
| `sessionSyncPssKb` | {'int': 19} |
| `storeFusePssKb` | {'int': 19} |
| `supervisorPssKb` | {'int': 19} |
| `systemdJournaldPssKb` | {'int': 19} |
| `systemdOtherPssKb` | {'int': 19} |
| `trustAnchorsPssKb` | {'int': 19} |
| `uaGovernorPssKb` | {'int': 19} |
| `unrecognizedNodeProcesses` | {'int': 19} |
| `unrecognizedNodePssKb` | {'int': 19} |
| `unrecognizedOtherPssKb` | {'int': 19} |
| `webBotAuthPssKb` | {'int': 19} |
| `websockifyPssKb` | {'int': 19} |
| `windowRouterPssKb` | {'int': 19} |
| `x11vncPssKb` | {'int': 19} |
| `xfcePanelPssKb` | {'int': 19} |
| `xfwm4PssKb` | {'int': 19} |
| `xvfbPssKb` | {'int': 19} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=19 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
