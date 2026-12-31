# sandbox_telemetry_parse — 2026-12-31 02:11:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3982284 lines=5665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2570 |
| `process_role_sample` | 2570 |
| `store_fuse_start` | 513 |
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
| `chromeBrowserPssKb` | {'int': 2570} |
| `chromeGpuPssKb` | {'int': 2570} |
| `chromeOtherPssKb` | {'int': 2570} |
| `chromeProcesses` | {'int': 2570} |
| `chromeProfiles` | {'int': 2570} |
| `chromeRendererMaxPssKb` | {'int': 2570} |
| `chromeRendererPssKb` | {'int': 2570} |
| `chromeRenderers` | {'int': 2570} |
| `chromeTabs` | {'int': 2570} |
| `chromeTabsProbedProfiles` | {'int': 2570} |
| `chromeUtilityPssKb` | {'int': 2570} |
| `desktopPssKb` | {'int': 2570} |
| `hostPssKb` | {'int': 2570} |
| `initMode` | {'str': 2570} |
| `kind` | {'str': 2570} |
| `memAvailableKb` | {'int': 2570} |
| `memTotalKb` | {'int': 2570} |
| `memoryTuning` | {'bool': 2570} |
| `otherPssKb` | {'int': 2570} |
| `processes` | {'int': 2570} |
| `pssFallbackProcesses` | {'int': 2570} |
| `pssShmemKb` | {'int': 2570} |
| `shmemKb` | {'int': 2570} |
| `systemdProcesses` | {'int': 2570} |
| `systemdPssKb` | {'int': 2570} |
| `tmpfsDevShmKb` | {'int': 2570} |
| `tmpfsOtherKb` | {'int': 2570} |
| `tmpfsRunKb` | {'int': 2570} |
| `tmpfsRunUserKb` | {'int': 2570} |
| `tmpfsTailnetKb` | {'int': 2570} |
| `tmpfsTotalUsedKb` | {'int': 2570} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2570} |
| `boundedLogPssKb` | {'int': 2570} |
| `boxNodeOtherPssKb` | {'int': 2570} |
| `boxSystemPssKb` | {'int': 2570} |
| `cookiePersistPssKb` | {'int': 2570} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2570} |
| `desktopOtherPssKb` | {'int': 2570} |
| `egressTunnelPssKb` | {'int': 2570} |
| `execDaemonPrimaryPssKb` | {'int': 2570} |
| `execDaemonWindowProcesses` | {'int': 2570} |
| `execDaemonWindowPssKb` | {'int': 2570} |
| `exitWatchPssKb` | {'int': 2570} |
| `kind` | {'str': 2570} |
| `memoryTuning` | {'bool': 2570} |
| `memoryWatchPssKb` | {'int': 2570} |
| `picomPssKb` | {'int': 2570} |
| `playwrightServerPssKb` | {'int': 2570} |
| `playwrightWorkerPssKb` | {'int': 2570} |
| `sandHostPssKb` | {'int': 2570} |
| `sessionSyncPssKb` | {'int': 2570} |
| `storeFusePssKb` | {'int': 2570} |
| `supervisorPssKb` | {'int': 2570} |
| `systemdJournaldPssKb` | {'int': 2570} |
| `systemdOtherPssKb` | {'int': 2570} |
| `trustAnchorsPssKb` | {'int': 2570} |
| `uaGovernorPssKb` | {'int': 2570} |
| `unrecognizedNodeProcesses` | {'int': 2570} |
| `unrecognizedNodePssKb` | {'int': 2570} |
| `unrecognizedOtherPssKb` | {'int': 2570} |
| `webBotAuthPssKb` | {'int': 2570} |
| `websockifyPssKb` | {'int': 2570} |
| `windowRouterPssKb` | {'int': 2570} |
| `x11vncPssKb` | {'int': 2570} |
| `xfcePanelPssKb` | {'int': 2570} |
| `xfwm4PssKb` | {'int': 2570} |
| `xvfbPssKb` | {'int': 2570} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 513} |
| `kind` | {'str': 513} |
| `source` | {'str': 513} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2570 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
