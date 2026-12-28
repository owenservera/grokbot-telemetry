# sandbox_telemetry_parse — 2026-12-28 21:27:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=478015 lines=689
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 308 |
| `process_role_sample` | 308 |
| `store_fuse_start` | 65 |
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
| `chromeBrowserPssKb` | {'int': 308} |
| `chromeGpuPssKb` | {'int': 308} |
| `chromeOtherPssKb` | {'int': 308} |
| `chromeProcesses` | {'int': 308} |
| `chromeProfiles` | {'int': 308} |
| `chromeRendererMaxPssKb` | {'int': 308} |
| `chromeRendererPssKb` | {'int': 308} |
| `chromeRenderers` | {'int': 308} |
| `chromeTabs` | {'int': 308} |
| `chromeTabsProbedProfiles` | {'int': 308} |
| `chromeUtilityPssKb` | {'int': 308} |
| `desktopPssKb` | {'int': 308} |
| `hostPssKb` | {'int': 308} |
| `initMode` | {'str': 308} |
| `kind` | {'str': 308} |
| `memAvailableKb` | {'int': 308} |
| `memTotalKb` | {'int': 308} |
| `memoryTuning` | {'bool': 308} |
| `otherPssKb` | {'int': 308} |
| `processes` | {'int': 308} |
| `pssFallbackProcesses` | {'int': 308} |
| `pssShmemKb` | {'int': 308} |
| `shmemKb` | {'int': 308} |
| `systemdProcesses` | {'int': 308} |
| `systemdPssKb` | {'int': 308} |
| `tmpfsDevShmKb` | {'int': 308} |
| `tmpfsOtherKb` | {'int': 308} |
| `tmpfsRunKb` | {'int': 308} |
| `tmpfsRunUserKb` | {'int': 308} |
| `tmpfsTailnetKb` | {'int': 308} |
| `tmpfsTotalUsedKb` | {'int': 308} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 308} |
| `boundedLogPssKb` | {'int': 308} |
| `boxNodeOtherPssKb` | {'int': 308} |
| `boxSystemPssKb` | {'int': 308} |
| `cookiePersistPssKb` | {'int': 308} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 308} |
| `desktopOtherPssKb` | {'int': 308} |
| `egressTunnelPssKb` | {'int': 308} |
| `execDaemonPrimaryPssKb` | {'int': 308} |
| `execDaemonWindowProcesses` | {'int': 308} |
| `execDaemonWindowPssKb` | {'int': 308} |
| `exitWatchPssKb` | {'int': 308} |
| `kind` | {'str': 308} |
| `memoryTuning` | {'bool': 308} |
| `memoryWatchPssKb` | {'int': 308} |
| `picomPssKb` | {'int': 308} |
| `playwrightServerPssKb` | {'int': 308} |
| `playwrightWorkerPssKb` | {'int': 308} |
| `sandHostPssKb` | {'int': 308} |
| `sessionSyncPssKb` | {'int': 308} |
| `storeFusePssKb` | {'int': 308} |
| `supervisorPssKb` | {'int': 308} |
| `systemdJournaldPssKb` | {'int': 308} |
| `systemdOtherPssKb` | {'int': 308} |
| `trustAnchorsPssKb` | {'int': 308} |
| `uaGovernorPssKb` | {'int': 308} |
| `unrecognizedNodeProcesses` | {'int': 308} |
| `unrecognizedNodePssKb` | {'int': 308} |
| `unrecognizedOtherPssKb` | {'int': 308} |
| `webBotAuthPssKb` | {'int': 308} |
| `websockifyPssKb` | {'int': 308} |
| `windowRouterPssKb` | {'int': 308} |
| `x11vncPssKb` | {'int': 308} |
| `xfcePanelPssKb` | {'int': 308} |
| `xfwm4PssKb` | {'int': 308} |
| `xvfbPssKb` | {'int': 308} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 65} |
| `kind` | {'str': 65} |
| `source` | {'str': 65} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=308 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
