# sandbox_telemetry_parse — 2026-12-28 20:16:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=400544 lines=579
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 258 |
| `process_role_sample` | 258 |
| `store_fuse_start` | 55 |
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
| `chromeBrowserPssKb` | {'int': 258} |
| `chromeGpuPssKb` | {'int': 258} |
| `chromeOtherPssKb` | {'int': 258} |
| `chromeProcesses` | {'int': 258} |
| `chromeProfiles` | {'int': 258} |
| `chromeRendererMaxPssKb` | {'int': 258} |
| `chromeRendererPssKb` | {'int': 258} |
| `chromeRenderers` | {'int': 258} |
| `chromeTabs` | {'int': 258} |
| `chromeTabsProbedProfiles` | {'int': 258} |
| `chromeUtilityPssKb` | {'int': 258} |
| `desktopPssKb` | {'int': 258} |
| `hostPssKb` | {'int': 258} |
| `initMode` | {'str': 258} |
| `kind` | {'str': 258} |
| `memAvailableKb` | {'int': 258} |
| `memTotalKb` | {'int': 258} |
| `memoryTuning` | {'bool': 258} |
| `otherPssKb` | {'int': 258} |
| `processes` | {'int': 258} |
| `pssFallbackProcesses` | {'int': 258} |
| `pssShmemKb` | {'int': 258} |
| `shmemKb` | {'int': 258} |
| `systemdProcesses` | {'int': 258} |
| `systemdPssKb` | {'int': 258} |
| `tmpfsDevShmKb` | {'int': 258} |
| `tmpfsOtherKb` | {'int': 258} |
| `tmpfsRunKb` | {'int': 258} |
| `tmpfsRunUserKb` | {'int': 258} |
| `tmpfsTailnetKb` | {'int': 258} |
| `tmpfsTotalUsedKb` | {'int': 258} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 258} |
| `boundedLogPssKb` | {'int': 258} |
| `boxNodeOtherPssKb` | {'int': 258} |
| `boxSystemPssKb` | {'int': 258} |
| `cookiePersistPssKb` | {'int': 258} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 258} |
| `desktopOtherPssKb` | {'int': 258} |
| `egressTunnelPssKb` | {'int': 258} |
| `execDaemonPrimaryPssKb` | {'int': 258} |
| `execDaemonWindowProcesses` | {'int': 258} |
| `execDaemonWindowPssKb` | {'int': 258} |
| `exitWatchPssKb` | {'int': 258} |
| `kind` | {'str': 258} |
| `memoryTuning` | {'bool': 258} |
| `memoryWatchPssKb` | {'int': 258} |
| `picomPssKb` | {'int': 258} |
| `playwrightServerPssKb` | {'int': 258} |
| `playwrightWorkerPssKb` | {'int': 258} |
| `sandHostPssKb` | {'int': 258} |
| `sessionSyncPssKb` | {'int': 258} |
| `storeFusePssKb` | {'int': 258} |
| `supervisorPssKb` | {'int': 258} |
| `systemdJournaldPssKb` | {'int': 258} |
| `systemdOtherPssKb` | {'int': 258} |
| `trustAnchorsPssKb` | {'int': 258} |
| `uaGovernorPssKb` | {'int': 258} |
| `unrecognizedNodeProcesses` | {'int': 258} |
| `unrecognizedNodePssKb` | {'int': 258} |
| `unrecognizedOtherPssKb` | {'int': 258} |
| `webBotAuthPssKb` | {'int': 258} |
| `websockifyPssKb` | {'int': 258} |
| `windowRouterPssKb` | {'int': 258} |
| `x11vncPssKb` | {'int': 258} |
| `xfcePanelPssKb` | {'int': 258} |
| `xfwm4PssKb` | {'int': 258} |
| `xvfbPssKb` | {'int': 258} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 55} |
| `kind` | {'str': 55} |
| `source` | {'str': 55} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=258 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
