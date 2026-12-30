# sandbox_telemetry_parse — 2026-12-30 23:16:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3799186 lines=5401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2452 |
| `process_role_sample` | 2452 |
| `store_fuse_start` | 485 |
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
| `chromeBrowserPssKb` | {'int': 2452} |
| `chromeGpuPssKb` | {'int': 2452} |
| `chromeOtherPssKb` | {'int': 2452} |
| `chromeProcesses` | {'int': 2452} |
| `chromeProfiles` | {'int': 2452} |
| `chromeRendererMaxPssKb` | {'int': 2452} |
| `chromeRendererPssKb` | {'int': 2452} |
| `chromeRenderers` | {'int': 2452} |
| `chromeTabs` | {'int': 2452} |
| `chromeTabsProbedProfiles` | {'int': 2452} |
| `chromeUtilityPssKb` | {'int': 2452} |
| `desktopPssKb` | {'int': 2452} |
| `hostPssKb` | {'int': 2452} |
| `initMode` | {'str': 2452} |
| `kind` | {'str': 2452} |
| `memAvailableKb` | {'int': 2452} |
| `memTotalKb` | {'int': 2452} |
| `memoryTuning` | {'bool': 2452} |
| `otherPssKb` | {'int': 2452} |
| `processes` | {'int': 2452} |
| `pssFallbackProcesses` | {'int': 2452} |
| `pssShmemKb` | {'int': 2452} |
| `shmemKb` | {'int': 2452} |
| `systemdProcesses` | {'int': 2452} |
| `systemdPssKb` | {'int': 2452} |
| `tmpfsDevShmKb` | {'int': 2452} |
| `tmpfsOtherKb` | {'int': 2452} |
| `tmpfsRunKb` | {'int': 2452} |
| `tmpfsRunUserKb` | {'int': 2452} |
| `tmpfsTailnetKb` | {'int': 2452} |
| `tmpfsTotalUsedKb` | {'int': 2452} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2452} |
| `boundedLogPssKb` | {'int': 2452} |
| `boxNodeOtherPssKb` | {'int': 2452} |
| `boxSystemPssKb` | {'int': 2452} |
| `cookiePersistPssKb` | {'int': 2452} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2452} |
| `desktopOtherPssKb` | {'int': 2452} |
| `egressTunnelPssKb` | {'int': 2452} |
| `execDaemonPrimaryPssKb` | {'int': 2452} |
| `execDaemonWindowProcesses` | {'int': 2452} |
| `execDaemonWindowPssKb` | {'int': 2452} |
| `exitWatchPssKb` | {'int': 2452} |
| `kind` | {'str': 2452} |
| `memoryTuning` | {'bool': 2452} |
| `memoryWatchPssKb` | {'int': 2452} |
| `picomPssKb` | {'int': 2452} |
| `playwrightServerPssKb` | {'int': 2452} |
| `playwrightWorkerPssKb` | {'int': 2452} |
| `sandHostPssKb` | {'int': 2452} |
| `sessionSyncPssKb` | {'int': 2452} |
| `storeFusePssKb` | {'int': 2452} |
| `supervisorPssKb` | {'int': 2452} |
| `systemdJournaldPssKb` | {'int': 2452} |
| `systemdOtherPssKb` | {'int': 2452} |
| `trustAnchorsPssKb` | {'int': 2452} |
| `uaGovernorPssKb` | {'int': 2452} |
| `unrecognizedNodeProcesses` | {'int': 2452} |
| `unrecognizedNodePssKb` | {'int': 2452} |
| `unrecognizedOtherPssKb` | {'int': 2452} |
| `webBotAuthPssKb` | {'int': 2452} |
| `websockifyPssKb` | {'int': 2452} |
| `windowRouterPssKb` | {'int': 2452} |
| `x11vncPssKb` | {'int': 2452} |
| `xfcePanelPssKb` | {'int': 2452} |
| `xfwm4PssKb` | {'int': 2452} |
| `xvfbPssKb` | {'int': 2452} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 485} |
| `kind` | {'str': 485} |
| `source` | {'str': 485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2452 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
