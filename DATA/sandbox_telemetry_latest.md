# sandbox_telemetry_parse — 2026-12-28 14:26:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6825 lines=17
## kind counts
| kind | count |
|------|------:|
| `boot_stage` | 4 |
| `memory_sample` | 4 |
| `process_role_sample` | 4 |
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
| `chromeBrowserPssKb` | {'int': 4} |
| `chromeGpuPssKb` | {'int': 4} |
| `chromeOtherPssKb` | {'int': 4} |
| `chromeProcesses` | {'int': 4} |
| `chromeProfiles` | {'int': 4} |
| `chromeRendererMaxPssKb` | {'int': 4} |
| `chromeRendererPssKb` | {'int': 4} |
| `chromeRenderers` | {'int': 4} |
| `chromeTabs` | {'int': 4} |
| `chromeTabsProbedProfiles` | {'int': 4} |
| `chromeUtilityPssKb` | {'int': 4} |
| `desktopPssKb` | {'int': 4} |
| `hostPssKb` | {'int': 4} |
| `initMode` | {'str': 4} |
| `kind` | {'str': 4} |
| `memAvailableKb` | {'int': 4} |
| `memTotalKb` | {'int': 4} |
| `memoryTuning` | {'bool': 4} |
| `otherPssKb` | {'int': 4} |
| `processes` | {'int': 4} |
| `pssFallbackProcesses` | {'int': 4} |
| `pssShmemKb` | {'int': 4} |
| `shmemKb` | {'int': 4} |
| `systemdProcesses` | {'int': 4} |
| `systemdPssKb` | {'int': 4} |
| `tmpfsDevShmKb` | {'int': 4} |
| `tmpfsOtherKb` | {'int': 4} |
| `tmpfsRunKb` | {'int': 4} |
| `tmpfsRunUserKb` | {'int': 4} |
| `tmpfsTailnetKb` | {'int': 4} |
| `tmpfsTotalUsedKb` | {'int': 4} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4} |
| `boundedLogPssKb` | {'int': 4} |
| `boxNodeOtherPssKb` | {'int': 4} |
| `boxSystemPssKb` | {'int': 4} |
| `cookiePersistPssKb` | {'int': 4} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4} |
| `desktopOtherPssKb` | {'int': 4} |
| `egressTunnelPssKb` | {'int': 4} |
| `execDaemonPrimaryPssKb` | {'int': 4} |
| `execDaemonWindowProcesses` | {'int': 4} |
| `execDaemonWindowPssKb` | {'int': 4} |
| `exitWatchPssKb` | {'int': 4} |
| `kind` | {'str': 4} |
| `memoryTuning` | {'bool': 4} |
| `memoryWatchPssKb` | {'int': 4} |
| `picomPssKb` | {'int': 4} |
| `playwrightServerPssKb` | {'int': 4} |
| `playwrightWorkerPssKb` | {'int': 4} |
| `sandHostPssKb` | {'int': 4} |
| `sessionSyncPssKb` | {'int': 4} |
| `storeFusePssKb` | {'int': 4} |
| `supervisorPssKb` | {'int': 4} |
| `systemdJournaldPssKb` | {'int': 4} |
| `systemdOtherPssKb` | {'int': 4} |
| `trustAnchorsPssKb` | {'int': 4} |
| `uaGovernorPssKb` | {'int': 4} |
| `unrecognizedNodeProcesses` | {'int': 4} |
| `unrecognizedNodePssKb` | {'int': 4} |
| `unrecognizedOtherPssKb` | {'int': 4} |
| `webBotAuthPssKb` | {'int': 4} |
| `websockifyPssKb` | {'int': 4} |
| `windowRouterPssKb` | {'int': 4} |
| `x11vncPssKb` | {'int': 4} |
| `xfcePanelPssKb` | {'int': 4} |
| `xfwm4PssKb` | {'int': 4} |
| `xvfbPssKb` | {'int': 4} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
