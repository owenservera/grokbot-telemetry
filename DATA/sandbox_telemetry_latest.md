# sandbox_telemetry_parse — 2026-12-28 14:57:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=45440 lines=69
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 29 |
| `process_role_sample` | 29 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `store_fuse_start` | 3 |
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
| `chromeBrowserPssKb` | {'int': 29} |
| `chromeGpuPssKb` | {'int': 29} |
| `chromeOtherPssKb` | {'int': 29} |
| `chromeProcesses` | {'int': 29} |
| `chromeProfiles` | {'int': 29} |
| `chromeRendererMaxPssKb` | {'int': 29} |
| `chromeRendererPssKb` | {'int': 29} |
| `chromeRenderers` | {'int': 29} |
| `chromeTabs` | {'int': 29} |
| `chromeTabsProbedProfiles` | {'int': 29} |
| `chromeUtilityPssKb` | {'int': 29} |
| `desktopPssKb` | {'int': 29} |
| `hostPssKb` | {'int': 29} |
| `initMode` | {'str': 29} |
| `kind` | {'str': 29} |
| `memAvailableKb` | {'int': 29} |
| `memTotalKb` | {'int': 29} |
| `memoryTuning` | {'bool': 29} |
| `otherPssKb` | {'int': 29} |
| `processes` | {'int': 29} |
| `pssFallbackProcesses` | {'int': 29} |
| `pssShmemKb` | {'int': 29} |
| `shmemKb` | {'int': 29} |
| `systemdProcesses` | {'int': 29} |
| `systemdPssKb` | {'int': 29} |
| `tmpfsDevShmKb` | {'int': 29} |
| `tmpfsOtherKb` | {'int': 29} |
| `tmpfsRunKb` | {'int': 29} |
| `tmpfsRunUserKb` | {'int': 29} |
| `tmpfsTailnetKb` | {'int': 29} |
| `tmpfsTotalUsedKb` | {'int': 29} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 29} |
| `boundedLogPssKb` | {'int': 29} |
| `boxNodeOtherPssKb` | {'int': 29} |
| `boxSystemPssKb` | {'int': 29} |
| `cookiePersistPssKb` | {'int': 29} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 29} |
| `desktopOtherPssKb` | {'int': 29} |
| `egressTunnelPssKb` | {'int': 29} |
| `execDaemonPrimaryPssKb` | {'int': 29} |
| `execDaemonWindowProcesses` | {'int': 29} |
| `execDaemonWindowPssKb` | {'int': 29} |
| `exitWatchPssKb` | {'int': 29} |
| `kind` | {'str': 29} |
| `memoryTuning` | {'bool': 29} |
| `memoryWatchPssKb` | {'int': 29} |
| `picomPssKb` | {'int': 29} |
| `playwrightServerPssKb` | {'int': 29} |
| `playwrightWorkerPssKb` | {'int': 29} |
| `sandHostPssKb` | {'int': 29} |
| `sessionSyncPssKb` | {'int': 29} |
| `storeFusePssKb` | {'int': 29} |
| `supervisorPssKb` | {'int': 29} |
| `systemdJournaldPssKb` | {'int': 29} |
| `systemdOtherPssKb` | {'int': 29} |
| `trustAnchorsPssKb` | {'int': 29} |
| `uaGovernorPssKb` | {'int': 29} |
| `unrecognizedNodeProcesses` | {'int': 29} |
| `unrecognizedNodePssKb` | {'int': 29} |
| `unrecognizedOtherPssKb` | {'int': 29} |
| `webBotAuthPssKb` | {'int': 29} |
| `websockifyPssKb` | {'int': 29} |
| `windowRouterPssKb` | {'int': 29} |
| `x11vncPssKb` | {'int': 29} |
| `xfcePanelPssKb` | {'int': 29} |
| `xfwm4PssKb` | {'int': 29} |
| `xvfbPssKb` | {'int': 29} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 3} |
| `kind` | {'str': 3} |
| `source` | {'str': 3} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=29 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
