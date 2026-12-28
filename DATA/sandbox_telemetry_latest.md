# sandbox_telemetry_parse — 2026-12-28 14:59:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=46978 lines=71
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 30 |
| `process_role_sample` | 30 |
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
| `chromeBrowserPssKb` | {'int': 30} |
| `chromeGpuPssKb` | {'int': 30} |
| `chromeOtherPssKb` | {'int': 30} |
| `chromeProcesses` | {'int': 30} |
| `chromeProfiles` | {'int': 30} |
| `chromeRendererMaxPssKb` | {'int': 30} |
| `chromeRendererPssKb` | {'int': 30} |
| `chromeRenderers` | {'int': 30} |
| `chromeTabs` | {'int': 30} |
| `chromeTabsProbedProfiles` | {'int': 30} |
| `chromeUtilityPssKb` | {'int': 30} |
| `desktopPssKb` | {'int': 30} |
| `hostPssKb` | {'int': 30} |
| `initMode` | {'str': 30} |
| `kind` | {'str': 30} |
| `memAvailableKb` | {'int': 30} |
| `memTotalKb` | {'int': 30} |
| `memoryTuning` | {'bool': 30} |
| `otherPssKb` | {'int': 30} |
| `processes` | {'int': 30} |
| `pssFallbackProcesses` | {'int': 30} |
| `pssShmemKb` | {'int': 30} |
| `shmemKb` | {'int': 30} |
| `systemdProcesses` | {'int': 30} |
| `systemdPssKb` | {'int': 30} |
| `tmpfsDevShmKb` | {'int': 30} |
| `tmpfsOtherKb` | {'int': 30} |
| `tmpfsRunKb` | {'int': 30} |
| `tmpfsRunUserKb` | {'int': 30} |
| `tmpfsTailnetKb` | {'int': 30} |
| `tmpfsTotalUsedKb` | {'int': 30} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 30} |
| `boundedLogPssKb` | {'int': 30} |
| `boxNodeOtherPssKb` | {'int': 30} |
| `boxSystemPssKb` | {'int': 30} |
| `cookiePersistPssKb` | {'int': 30} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 30} |
| `desktopOtherPssKb` | {'int': 30} |
| `egressTunnelPssKb` | {'int': 30} |
| `execDaemonPrimaryPssKb` | {'int': 30} |
| `execDaemonWindowProcesses` | {'int': 30} |
| `execDaemonWindowPssKb` | {'int': 30} |
| `exitWatchPssKb` | {'int': 30} |
| `kind` | {'str': 30} |
| `memoryTuning` | {'bool': 30} |
| `memoryWatchPssKb` | {'int': 30} |
| `picomPssKb` | {'int': 30} |
| `playwrightServerPssKb` | {'int': 30} |
| `playwrightWorkerPssKb` | {'int': 30} |
| `sandHostPssKb` | {'int': 30} |
| `sessionSyncPssKb` | {'int': 30} |
| `storeFusePssKb` | {'int': 30} |
| `supervisorPssKb` | {'int': 30} |
| `systemdJournaldPssKb` | {'int': 30} |
| `systemdOtherPssKb` | {'int': 30} |
| `trustAnchorsPssKb` | {'int': 30} |
| `uaGovernorPssKb` | {'int': 30} |
| `unrecognizedNodeProcesses` | {'int': 30} |
| `unrecognizedNodePssKb` | {'int': 30} |
| `unrecognizedOtherPssKb` | {'int': 30} |
| `webBotAuthPssKb` | {'int': 30} |
| `websockifyPssKb` | {'int': 30} |
| `windowRouterPssKb` | {'int': 30} |
| `x11vncPssKb` | {'int': 30} |
| `xfcePanelPssKb` | {'int': 30} |
| `xfwm4PssKb` | {'int': 30} |
| `xvfbPssKb` | {'int': 30} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 3} |
| `kind` | {'str': 3} |
| `source` | {'str': 3} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=30 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
