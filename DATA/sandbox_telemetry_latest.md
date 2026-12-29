# sandbox_telemetry_parse — 2026-12-29 16:32:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1751383 lines=2498
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1130 |
| `process_role_sample` | 1130 |
| `store_fuse_start` | 230 |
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
| `chromeBrowserPssKb` | {'int': 1130} |
| `chromeGpuPssKb` | {'int': 1130} |
| `chromeOtherPssKb` | {'int': 1130} |
| `chromeProcesses` | {'int': 1130} |
| `chromeProfiles` | {'int': 1130} |
| `chromeRendererMaxPssKb` | {'int': 1130} |
| `chromeRendererPssKb` | {'int': 1130} |
| `chromeRenderers` | {'int': 1130} |
| `chromeTabs` | {'int': 1130} |
| `chromeTabsProbedProfiles` | {'int': 1130} |
| `chromeUtilityPssKb` | {'int': 1130} |
| `desktopPssKb` | {'int': 1130} |
| `hostPssKb` | {'int': 1130} |
| `initMode` | {'str': 1130} |
| `kind` | {'str': 1130} |
| `memAvailableKb` | {'int': 1130} |
| `memTotalKb` | {'int': 1130} |
| `memoryTuning` | {'bool': 1130} |
| `otherPssKb` | {'int': 1130} |
| `processes` | {'int': 1130} |
| `pssFallbackProcesses` | {'int': 1130} |
| `pssShmemKb` | {'int': 1130} |
| `shmemKb` | {'int': 1130} |
| `systemdProcesses` | {'int': 1130} |
| `systemdPssKb` | {'int': 1130} |
| `tmpfsDevShmKb` | {'int': 1130} |
| `tmpfsOtherKb` | {'int': 1130} |
| `tmpfsRunKb` | {'int': 1130} |
| `tmpfsRunUserKb` | {'int': 1130} |
| `tmpfsTailnetKb` | {'int': 1130} |
| `tmpfsTotalUsedKb` | {'int': 1130} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1130} |
| `boundedLogPssKb` | {'int': 1130} |
| `boxNodeOtherPssKb` | {'int': 1130} |
| `boxSystemPssKb` | {'int': 1130} |
| `cookiePersistPssKb` | {'int': 1130} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1130} |
| `desktopOtherPssKb` | {'int': 1130} |
| `egressTunnelPssKb` | {'int': 1130} |
| `execDaemonPrimaryPssKb` | {'int': 1130} |
| `execDaemonWindowProcesses` | {'int': 1130} |
| `execDaemonWindowPssKb` | {'int': 1130} |
| `exitWatchPssKb` | {'int': 1130} |
| `kind` | {'str': 1130} |
| `memoryTuning` | {'bool': 1130} |
| `memoryWatchPssKb` | {'int': 1130} |
| `picomPssKb` | {'int': 1130} |
| `playwrightServerPssKb` | {'int': 1130} |
| `playwrightWorkerPssKb` | {'int': 1130} |
| `sandHostPssKb` | {'int': 1130} |
| `sessionSyncPssKb` | {'int': 1130} |
| `storeFusePssKb` | {'int': 1130} |
| `supervisorPssKb` | {'int': 1130} |
| `systemdJournaldPssKb` | {'int': 1130} |
| `systemdOtherPssKb` | {'int': 1130} |
| `trustAnchorsPssKb` | {'int': 1130} |
| `uaGovernorPssKb` | {'int': 1130} |
| `unrecognizedNodeProcesses` | {'int': 1130} |
| `unrecognizedNodePssKb` | {'int': 1130} |
| `unrecognizedOtherPssKb` | {'int': 1130} |
| `webBotAuthPssKb` | {'int': 1130} |
| `websockifyPssKb` | {'int': 1130} |
| `windowRouterPssKb` | {'int': 1130} |
| `x11vncPssKb` | {'int': 1130} |
| `xfcePanelPssKb` | {'int': 1130} |
| `xfwm4PssKb` | {'int': 1130} |
| `xvfbPssKb` | {'int': 1130} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 230} |
| `kind` | {'str': 230} |
| `source` | {'str': 230} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1130 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
