# sandbox_telemetry_parse — 2026-12-30 01:42:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2370316 lines=3367
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1530 |
| `process_role_sample` | 1530 |
| `store_fuse_start` | 299 |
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
| `chromeBrowserPssKb` | {'int': 1530} |
| `chromeGpuPssKb` | {'int': 1530} |
| `chromeOtherPssKb` | {'int': 1530} |
| `chromeProcesses` | {'int': 1530} |
| `chromeProfiles` | {'int': 1530} |
| `chromeRendererMaxPssKb` | {'int': 1530} |
| `chromeRendererPssKb` | {'int': 1530} |
| `chromeRenderers` | {'int': 1530} |
| `chromeTabs` | {'int': 1530} |
| `chromeTabsProbedProfiles` | {'int': 1530} |
| `chromeUtilityPssKb` | {'int': 1530} |
| `desktopPssKb` | {'int': 1530} |
| `hostPssKb` | {'int': 1530} |
| `initMode` | {'str': 1530} |
| `kind` | {'str': 1530} |
| `memAvailableKb` | {'int': 1530} |
| `memTotalKb` | {'int': 1530} |
| `memoryTuning` | {'bool': 1530} |
| `otherPssKb` | {'int': 1530} |
| `processes` | {'int': 1530} |
| `pssFallbackProcesses` | {'int': 1530} |
| `pssShmemKb` | {'int': 1530} |
| `shmemKb` | {'int': 1530} |
| `systemdProcesses` | {'int': 1530} |
| `systemdPssKb` | {'int': 1530} |
| `tmpfsDevShmKb` | {'int': 1530} |
| `tmpfsOtherKb` | {'int': 1530} |
| `tmpfsRunKb` | {'int': 1530} |
| `tmpfsRunUserKb` | {'int': 1530} |
| `tmpfsTailnetKb` | {'int': 1530} |
| `tmpfsTotalUsedKb` | {'int': 1530} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1530} |
| `boundedLogPssKb` | {'int': 1530} |
| `boxNodeOtherPssKb` | {'int': 1530} |
| `boxSystemPssKb` | {'int': 1530} |
| `cookiePersistPssKb` | {'int': 1530} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1530} |
| `desktopOtherPssKb` | {'int': 1530} |
| `egressTunnelPssKb` | {'int': 1530} |
| `execDaemonPrimaryPssKb` | {'int': 1530} |
| `execDaemonWindowProcesses` | {'int': 1530} |
| `execDaemonWindowPssKb` | {'int': 1530} |
| `exitWatchPssKb` | {'int': 1530} |
| `kind` | {'str': 1530} |
| `memoryTuning` | {'bool': 1530} |
| `memoryWatchPssKb` | {'int': 1530} |
| `picomPssKb` | {'int': 1530} |
| `playwrightServerPssKb` | {'int': 1530} |
| `playwrightWorkerPssKb` | {'int': 1530} |
| `sandHostPssKb` | {'int': 1530} |
| `sessionSyncPssKb` | {'int': 1530} |
| `storeFusePssKb` | {'int': 1530} |
| `supervisorPssKb` | {'int': 1530} |
| `systemdJournaldPssKb` | {'int': 1530} |
| `systemdOtherPssKb` | {'int': 1530} |
| `trustAnchorsPssKb` | {'int': 1530} |
| `uaGovernorPssKb` | {'int': 1530} |
| `unrecognizedNodeProcesses` | {'int': 1530} |
| `unrecognizedNodePssKb` | {'int': 1530} |
| `unrecognizedOtherPssKb` | {'int': 1530} |
| `webBotAuthPssKb` | {'int': 1530} |
| `websockifyPssKb` | {'int': 1530} |
| `windowRouterPssKb` | {'int': 1530} |
| `x11vncPssKb` | {'int': 1530} |
| `xfcePanelPssKb` | {'int': 1530} |
| `xfwm4PssKb` | {'int': 1530} |
| `xvfbPssKb` | {'int': 1530} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 299} |
| `kind` | {'str': 299} |
| `source` | {'str': 299} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1530 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
