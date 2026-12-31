# sandbox_telemetry_parse — 2026-12-31 16:31:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4914223 lines=6999
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3171 |
| `process_role_sample` | 3171 |
| `store_fuse_start` | 645 |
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
| `chromeBrowserPssKb` | {'int': 3171} |
| `chromeGpuPssKb` | {'int': 3171} |
| `chromeOtherPssKb` | {'int': 3171} |
| `chromeProcesses` | {'int': 3171} |
| `chromeProfiles` | {'int': 3171} |
| `chromeRendererMaxPssKb` | {'int': 3171} |
| `chromeRendererPssKb` | {'int': 3171} |
| `chromeRenderers` | {'int': 3171} |
| `chromeTabs` | {'int': 3171} |
| `chromeTabsProbedProfiles` | {'int': 3171} |
| `chromeUtilityPssKb` | {'int': 3171} |
| `desktopPssKb` | {'int': 3171} |
| `hostPssKb` | {'int': 3171} |
| `initMode` | {'str': 3171} |
| `kind` | {'str': 3171} |
| `memAvailableKb` | {'int': 3171} |
| `memTotalKb` | {'int': 3171} |
| `memoryTuning` | {'bool': 3171} |
| `otherPssKb` | {'int': 3171} |
| `processes` | {'int': 3171} |
| `pssFallbackProcesses` | {'int': 3171} |
| `pssShmemKb` | {'int': 3171} |
| `shmemKb` | {'int': 3171} |
| `systemdProcesses` | {'int': 3171} |
| `systemdPssKb` | {'int': 3171} |
| `tmpfsDevShmKb` | {'int': 3171} |
| `tmpfsOtherKb` | {'int': 3171} |
| `tmpfsRunKb` | {'int': 3171} |
| `tmpfsRunUserKb` | {'int': 3171} |
| `tmpfsTailnetKb` | {'int': 3171} |
| `tmpfsTotalUsedKb` | {'int': 3171} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3171} |
| `boundedLogPssKb` | {'int': 3171} |
| `boxNodeOtherPssKb` | {'int': 3171} |
| `boxSystemPssKb` | {'int': 3171} |
| `cookiePersistPssKb` | {'int': 3171} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3171} |
| `desktopOtherPssKb` | {'int': 3171} |
| `egressTunnelPssKb` | {'int': 3171} |
| `execDaemonPrimaryPssKb` | {'int': 3171} |
| `execDaemonWindowProcesses` | {'int': 3171} |
| `execDaemonWindowPssKb` | {'int': 3171} |
| `exitWatchPssKb` | {'int': 3171} |
| `kind` | {'str': 3171} |
| `memoryTuning` | {'bool': 3171} |
| `memoryWatchPssKb` | {'int': 3171} |
| `picomPssKb` | {'int': 3171} |
| `playwrightServerPssKb` | {'int': 3171} |
| `playwrightWorkerPssKb` | {'int': 3171} |
| `sandHostPssKb` | {'int': 3171} |
| `sessionSyncPssKb` | {'int': 3171} |
| `storeFusePssKb` | {'int': 3171} |
| `supervisorPssKb` | {'int': 3171} |
| `systemdJournaldPssKb` | {'int': 3171} |
| `systemdOtherPssKb` | {'int': 3171} |
| `trustAnchorsPssKb` | {'int': 3171} |
| `uaGovernorPssKb` | {'int': 3171} |
| `unrecognizedNodeProcesses` | {'int': 3171} |
| `unrecognizedNodePssKb` | {'int': 3171} |
| `unrecognizedOtherPssKb` | {'int': 3171} |
| `webBotAuthPssKb` | {'int': 3171} |
| `websockifyPssKb` | {'int': 3171} |
| `windowRouterPssKb` | {'int': 3171} |
| `x11vncPssKb` | {'int': 3171} |
| `xfcePanelPssKb` | {'int': 3171} |
| `xfwm4PssKb` | {'int': 3171} |
| `xvfbPssKb` | {'int': 3171} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 645} |
| `kind` | {'str': 645} |
| `source` | {'str': 645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3171 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
