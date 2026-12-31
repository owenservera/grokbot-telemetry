# sandbox_telemetry_parse — 2026-12-31 19:08:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5060692 lines=7217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3265 |
| `process_role_sample` | 3265 |
| `store_fuse_start` | 675 |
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
| `chromeBrowserPssKb` | {'int': 3265} |
| `chromeGpuPssKb` | {'int': 3265} |
| `chromeOtherPssKb` | {'int': 3265} |
| `chromeProcesses` | {'int': 3265} |
| `chromeProfiles` | {'int': 3265} |
| `chromeRendererMaxPssKb` | {'int': 3265} |
| `chromeRendererPssKb` | {'int': 3265} |
| `chromeRenderers` | {'int': 3265} |
| `chromeTabs` | {'int': 3265} |
| `chromeTabsProbedProfiles` | {'int': 3265} |
| `chromeUtilityPssKb` | {'int': 3265} |
| `desktopPssKb` | {'int': 3265} |
| `hostPssKb` | {'int': 3265} |
| `initMode` | {'str': 3265} |
| `kind` | {'str': 3265} |
| `memAvailableKb` | {'int': 3265} |
| `memTotalKb` | {'int': 3265} |
| `memoryTuning` | {'bool': 3265} |
| `otherPssKb` | {'int': 3265} |
| `processes` | {'int': 3265} |
| `pssFallbackProcesses` | {'int': 3265} |
| `pssShmemKb` | {'int': 3265} |
| `shmemKb` | {'int': 3265} |
| `systemdProcesses` | {'int': 3265} |
| `systemdPssKb` | {'int': 3265} |
| `tmpfsDevShmKb` | {'int': 3265} |
| `tmpfsOtherKb` | {'int': 3265} |
| `tmpfsRunKb` | {'int': 3265} |
| `tmpfsRunUserKb` | {'int': 3265} |
| `tmpfsTailnetKb` | {'int': 3265} |
| `tmpfsTotalUsedKb` | {'int': 3265} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3265} |
| `boundedLogPssKb` | {'int': 3265} |
| `boxNodeOtherPssKb` | {'int': 3265} |
| `boxSystemPssKb` | {'int': 3265} |
| `cookiePersistPssKb` | {'int': 3265} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3265} |
| `desktopOtherPssKb` | {'int': 3265} |
| `egressTunnelPssKb` | {'int': 3265} |
| `execDaemonPrimaryPssKb` | {'int': 3265} |
| `execDaemonWindowProcesses` | {'int': 3265} |
| `execDaemonWindowPssKb` | {'int': 3265} |
| `exitWatchPssKb` | {'int': 3265} |
| `kind` | {'str': 3265} |
| `memoryTuning` | {'bool': 3265} |
| `memoryWatchPssKb` | {'int': 3265} |
| `picomPssKb` | {'int': 3265} |
| `playwrightServerPssKb` | {'int': 3265} |
| `playwrightWorkerPssKb` | {'int': 3265} |
| `sandHostPssKb` | {'int': 3265} |
| `sessionSyncPssKb` | {'int': 3265} |
| `storeFusePssKb` | {'int': 3265} |
| `supervisorPssKb` | {'int': 3265} |
| `systemdJournaldPssKb` | {'int': 3265} |
| `systemdOtherPssKb` | {'int': 3265} |
| `trustAnchorsPssKb` | {'int': 3265} |
| `uaGovernorPssKb` | {'int': 3265} |
| `unrecognizedNodeProcesses` | {'int': 3265} |
| `unrecognizedNodePssKb` | {'int': 3265} |
| `unrecognizedOtherPssKb` | {'int': 3265} |
| `webBotAuthPssKb` | {'int': 3265} |
| `websockifyPssKb` | {'int': 3265} |
| `windowRouterPssKb` | {'int': 3265} |
| `x11vncPssKb` | {'int': 3265} |
| `xfcePanelPssKb` | {'int': 3265} |
| `xfwm4PssKb` | {'int': 3265} |
| `xvfbPssKb` | {'int': 3265} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 675} |
| `kind` | {'str': 675} |
| `source` | {'str': 675} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3265 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
