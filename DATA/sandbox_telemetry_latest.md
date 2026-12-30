# sandbox_telemetry_parse — 2026-12-30 14:35:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3226938 lines=4582
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2083 |
| `process_role_sample` | 2083 |
| `store_fuse_start` | 408 |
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
| `chromeBrowserPssKb` | {'int': 2083} |
| `chromeGpuPssKb` | {'int': 2083} |
| `chromeOtherPssKb` | {'int': 2083} |
| `chromeProcesses` | {'int': 2083} |
| `chromeProfiles` | {'int': 2083} |
| `chromeRendererMaxPssKb` | {'int': 2083} |
| `chromeRendererPssKb` | {'int': 2083} |
| `chromeRenderers` | {'int': 2083} |
| `chromeTabs` | {'int': 2083} |
| `chromeTabsProbedProfiles` | {'int': 2083} |
| `chromeUtilityPssKb` | {'int': 2083} |
| `desktopPssKb` | {'int': 2083} |
| `hostPssKb` | {'int': 2083} |
| `initMode` | {'str': 2083} |
| `kind` | {'str': 2083} |
| `memAvailableKb` | {'int': 2083} |
| `memTotalKb` | {'int': 2083} |
| `memoryTuning` | {'bool': 2083} |
| `otherPssKb` | {'int': 2083} |
| `processes` | {'int': 2083} |
| `pssFallbackProcesses` | {'int': 2083} |
| `pssShmemKb` | {'int': 2083} |
| `shmemKb` | {'int': 2083} |
| `systemdProcesses` | {'int': 2083} |
| `systemdPssKb` | {'int': 2083} |
| `tmpfsDevShmKb` | {'int': 2083} |
| `tmpfsOtherKb` | {'int': 2083} |
| `tmpfsRunKb` | {'int': 2083} |
| `tmpfsRunUserKb` | {'int': 2083} |
| `tmpfsTailnetKb` | {'int': 2083} |
| `tmpfsTotalUsedKb` | {'int': 2083} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2083} |
| `boundedLogPssKb` | {'int': 2083} |
| `boxNodeOtherPssKb` | {'int': 2083} |
| `boxSystemPssKb` | {'int': 2083} |
| `cookiePersistPssKb` | {'int': 2083} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2083} |
| `desktopOtherPssKb` | {'int': 2083} |
| `egressTunnelPssKb` | {'int': 2083} |
| `execDaemonPrimaryPssKb` | {'int': 2083} |
| `execDaemonWindowProcesses` | {'int': 2083} |
| `execDaemonWindowPssKb` | {'int': 2083} |
| `exitWatchPssKb` | {'int': 2083} |
| `kind` | {'str': 2083} |
| `memoryTuning` | {'bool': 2083} |
| `memoryWatchPssKb` | {'int': 2083} |
| `picomPssKb` | {'int': 2083} |
| `playwrightServerPssKb` | {'int': 2083} |
| `playwrightWorkerPssKb` | {'int': 2083} |
| `sandHostPssKb` | {'int': 2083} |
| `sessionSyncPssKb` | {'int': 2083} |
| `storeFusePssKb` | {'int': 2083} |
| `supervisorPssKb` | {'int': 2083} |
| `systemdJournaldPssKb` | {'int': 2083} |
| `systemdOtherPssKb` | {'int': 2083} |
| `trustAnchorsPssKb` | {'int': 2083} |
| `uaGovernorPssKb` | {'int': 2083} |
| `unrecognizedNodeProcesses` | {'int': 2083} |
| `unrecognizedNodePssKb` | {'int': 2083} |
| `unrecognizedOtherPssKb` | {'int': 2083} |
| `webBotAuthPssKb` | {'int': 2083} |
| `websockifyPssKb` | {'int': 2083} |
| `windowRouterPssKb` | {'int': 2083} |
| `x11vncPssKb` | {'int': 2083} |
| `xfcePanelPssKb` | {'int': 2083} |
| `xfwm4PssKb` | {'int': 2083} |
| `xvfbPssKb` | {'int': 2083} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 408} |
| `kind` | {'str': 408} |
| `source` | {'str': 408} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2083 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
