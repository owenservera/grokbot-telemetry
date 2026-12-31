# sandbox_telemetry_parse — 2026-12-31 23:01:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5313579 lines=7581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3428 |
| `process_role_sample` | 3428 |
| `store_fuse_start` | 713 |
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
| `chromeBrowserPssKb` | {'int': 3428} |
| `chromeGpuPssKb` | {'int': 3428} |
| `chromeOtherPssKb` | {'int': 3428} |
| `chromeProcesses` | {'int': 3428} |
| `chromeProfiles` | {'int': 3428} |
| `chromeRendererMaxPssKb` | {'int': 3428} |
| `chromeRendererPssKb` | {'int': 3428} |
| `chromeRenderers` | {'int': 3428} |
| `chromeTabs` | {'int': 3428} |
| `chromeTabsProbedProfiles` | {'int': 3428} |
| `chromeUtilityPssKb` | {'int': 3428} |
| `desktopPssKb` | {'int': 3428} |
| `hostPssKb` | {'int': 3428} |
| `initMode` | {'str': 3428} |
| `kind` | {'str': 3428} |
| `memAvailableKb` | {'int': 3428} |
| `memTotalKb` | {'int': 3428} |
| `memoryTuning` | {'bool': 3428} |
| `otherPssKb` | {'int': 3428} |
| `processes` | {'int': 3428} |
| `pssFallbackProcesses` | {'int': 3428} |
| `pssShmemKb` | {'int': 3428} |
| `shmemKb` | {'int': 3428} |
| `systemdProcesses` | {'int': 3428} |
| `systemdPssKb` | {'int': 3428} |
| `tmpfsDevShmKb` | {'int': 3428} |
| `tmpfsOtherKb` | {'int': 3428} |
| `tmpfsRunKb` | {'int': 3428} |
| `tmpfsRunUserKb` | {'int': 3428} |
| `tmpfsTailnetKb` | {'int': 3428} |
| `tmpfsTotalUsedKb` | {'int': 3428} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3428} |
| `boundedLogPssKb` | {'int': 3428} |
| `boxNodeOtherPssKb` | {'int': 3428} |
| `boxSystemPssKb` | {'int': 3428} |
| `cookiePersistPssKb` | {'int': 3428} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3428} |
| `desktopOtherPssKb` | {'int': 3428} |
| `egressTunnelPssKb` | {'int': 3428} |
| `execDaemonPrimaryPssKb` | {'int': 3428} |
| `execDaemonWindowProcesses` | {'int': 3428} |
| `execDaemonWindowPssKb` | {'int': 3428} |
| `exitWatchPssKb` | {'int': 3428} |
| `kind` | {'str': 3428} |
| `memoryTuning` | {'bool': 3428} |
| `memoryWatchPssKb` | {'int': 3428} |
| `picomPssKb` | {'int': 3428} |
| `playwrightServerPssKb` | {'int': 3428} |
| `playwrightWorkerPssKb` | {'int': 3428} |
| `sandHostPssKb` | {'int': 3428} |
| `sessionSyncPssKb` | {'int': 3428} |
| `storeFusePssKb` | {'int': 3428} |
| `supervisorPssKb` | {'int': 3428} |
| `systemdJournaldPssKb` | {'int': 3428} |
| `systemdOtherPssKb` | {'int': 3428} |
| `trustAnchorsPssKb` | {'int': 3428} |
| `uaGovernorPssKb` | {'int': 3428} |
| `unrecognizedNodeProcesses` | {'int': 3428} |
| `unrecognizedNodePssKb` | {'int': 3428} |
| `unrecognizedOtherPssKb` | {'int': 3428} |
| `webBotAuthPssKb` | {'int': 3428} |
| `websockifyPssKb` | {'int': 3428} |
| `windowRouterPssKb` | {'int': 3428} |
| `x11vncPssKb` | {'int': 3428} |
| `xfcePanelPssKb` | {'int': 3428} |
| `xfwm4PssKb` | {'int': 3428} |
| `xvfbPssKb` | {'int': 3428} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 713} |
| `kind` | {'str': 713} |
| `source` | {'str': 713} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3428 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
