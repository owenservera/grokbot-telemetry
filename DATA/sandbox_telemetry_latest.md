# sandbox_telemetry_parse — 2026-12-31 05:20:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4183890 lines=5954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2700 |
| `process_role_sample` | 2700 |
| `store_fuse_start` | 542 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2700} |
| `chromeGpuPssKb` | {'int': 2700} |
| `chromeOtherPssKb` | {'int': 2700} |
| `chromeProcesses` | {'int': 2700} |
| `chromeProfiles` | {'int': 2700} |
| `chromeRendererMaxPssKb` | {'int': 2700} |
| `chromeRendererPssKb` | {'int': 2700} |
| `chromeRenderers` | {'int': 2700} |
| `chromeTabs` | {'int': 2700} |
| `chromeTabsProbedProfiles` | {'int': 2700} |
| `chromeUtilityPssKb` | {'int': 2700} |
| `desktopPssKb` | {'int': 2700} |
| `hostPssKb` | {'int': 2700} |
| `initMode` | {'str': 2700} |
| `kind` | {'str': 2700} |
| `memAvailableKb` | {'int': 2700} |
| `memTotalKb` | {'int': 2700} |
| `memoryTuning` | {'bool': 2700} |
| `otherPssKb` | {'int': 2700} |
| `processes` | {'int': 2700} |
| `pssFallbackProcesses` | {'int': 2700} |
| `pssShmemKb` | {'int': 2700} |
| `shmemKb` | {'int': 2700} |
| `systemdProcesses` | {'int': 2700} |
| `systemdPssKb` | {'int': 2700} |
| `tmpfsDevShmKb` | {'int': 2700} |
| `tmpfsOtherKb` | {'int': 2700} |
| `tmpfsRunKb` | {'int': 2700} |
| `tmpfsRunUserKb` | {'int': 2700} |
| `tmpfsTailnetKb` | {'int': 2700} |
| `tmpfsTotalUsedKb` | {'int': 2700} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2700} |
| `boundedLogPssKb` | {'int': 2700} |
| `boxNodeOtherPssKb` | {'int': 2700} |
| `boxSystemPssKb` | {'int': 2700} |
| `cookiePersistPssKb` | {'int': 2700} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2700} |
| `desktopOtherPssKb` | {'int': 2700} |
| `egressTunnelPssKb` | {'int': 2700} |
| `execDaemonPrimaryPssKb` | {'int': 2700} |
| `execDaemonWindowProcesses` | {'int': 2700} |
| `execDaemonWindowPssKb` | {'int': 2700} |
| `exitWatchPssKb` | {'int': 2700} |
| `kind` | {'str': 2700} |
| `memoryTuning` | {'bool': 2700} |
| `memoryWatchPssKb` | {'int': 2700} |
| `picomPssKb` | {'int': 2700} |
| `playwrightServerPssKb` | {'int': 2700} |
| `playwrightWorkerPssKb` | {'int': 2700} |
| `sandHostPssKb` | {'int': 2700} |
| `sessionSyncPssKb` | {'int': 2700} |
| `storeFusePssKb` | {'int': 2700} |
| `supervisorPssKb` | {'int': 2700} |
| `systemdJournaldPssKb` | {'int': 2700} |
| `systemdOtherPssKb` | {'int': 2700} |
| `trustAnchorsPssKb` | {'int': 2700} |
| `uaGovernorPssKb` | {'int': 2700} |
| `unrecognizedNodeProcesses` | {'int': 2700} |
| `unrecognizedNodePssKb` | {'int': 2700} |
| `unrecognizedOtherPssKb` | {'int': 2700} |
| `webBotAuthPssKb` | {'int': 2700} |
| `websockifyPssKb` | {'int': 2700} |
| `windowRouterPssKb` | {'int': 2700} |
| `x11vncPssKb` | {'int': 2700} |
| `xfcePanelPssKb` | {'int': 2700} |
| `xfwm4PssKb` | {'int': 2700} |
| `xvfbPssKb` | {'int': 2700} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 542} |
| `kind` | {'str': 542} |
| `source` | {'str': 542} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2700 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
