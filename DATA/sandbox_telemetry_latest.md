# sandbox_telemetry_parse — 2026-12-28 21:24:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=474871 lines=684
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 306 |
| `process_role_sample` | 306 |
| `store_fuse_start` | 64 |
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
| `chromeBrowserPssKb` | {'int': 306} |
| `chromeGpuPssKb` | {'int': 306} |
| `chromeOtherPssKb` | {'int': 306} |
| `chromeProcesses` | {'int': 306} |
| `chromeProfiles` | {'int': 306} |
| `chromeRendererMaxPssKb` | {'int': 306} |
| `chromeRendererPssKb` | {'int': 306} |
| `chromeRenderers` | {'int': 306} |
| `chromeTabs` | {'int': 306} |
| `chromeTabsProbedProfiles` | {'int': 306} |
| `chromeUtilityPssKb` | {'int': 306} |
| `desktopPssKb` | {'int': 306} |
| `hostPssKb` | {'int': 306} |
| `initMode` | {'str': 306} |
| `kind` | {'str': 306} |
| `memAvailableKb` | {'int': 306} |
| `memTotalKb` | {'int': 306} |
| `memoryTuning` | {'bool': 306} |
| `otherPssKb` | {'int': 306} |
| `processes` | {'int': 306} |
| `pssFallbackProcesses` | {'int': 306} |
| `pssShmemKb` | {'int': 306} |
| `shmemKb` | {'int': 306} |
| `systemdProcesses` | {'int': 306} |
| `systemdPssKb` | {'int': 306} |
| `tmpfsDevShmKb` | {'int': 306} |
| `tmpfsOtherKb` | {'int': 306} |
| `tmpfsRunKb` | {'int': 306} |
| `tmpfsRunUserKb` | {'int': 306} |
| `tmpfsTailnetKb` | {'int': 306} |
| `tmpfsTotalUsedKb` | {'int': 306} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 306} |
| `boundedLogPssKb` | {'int': 306} |
| `boxNodeOtherPssKb` | {'int': 306} |
| `boxSystemPssKb` | {'int': 306} |
| `cookiePersistPssKb` | {'int': 306} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 306} |
| `desktopOtherPssKb` | {'int': 306} |
| `egressTunnelPssKb` | {'int': 306} |
| `execDaemonPrimaryPssKb` | {'int': 306} |
| `execDaemonWindowProcesses` | {'int': 306} |
| `execDaemonWindowPssKb` | {'int': 306} |
| `exitWatchPssKb` | {'int': 306} |
| `kind` | {'str': 306} |
| `memoryTuning` | {'bool': 306} |
| `memoryWatchPssKb` | {'int': 306} |
| `picomPssKb` | {'int': 306} |
| `playwrightServerPssKb` | {'int': 306} |
| `playwrightWorkerPssKb` | {'int': 306} |
| `sandHostPssKb` | {'int': 306} |
| `sessionSyncPssKb` | {'int': 306} |
| `storeFusePssKb` | {'int': 306} |
| `supervisorPssKb` | {'int': 306} |
| `systemdJournaldPssKb` | {'int': 306} |
| `systemdOtherPssKb` | {'int': 306} |
| `trustAnchorsPssKb` | {'int': 306} |
| `uaGovernorPssKb` | {'int': 306} |
| `unrecognizedNodeProcesses` | {'int': 306} |
| `unrecognizedNodePssKb` | {'int': 306} |
| `unrecognizedOtherPssKb` | {'int': 306} |
| `webBotAuthPssKb` | {'int': 306} |
| `websockifyPssKb` | {'int': 306} |
| `windowRouterPssKb` | {'int': 306} |
| `x11vncPssKb` | {'int': 306} |
| `xfcePanelPssKb` | {'int': 306} |
| `xfwm4PssKb` | {'int': 306} |
| `xvfbPssKb` | {'int': 306} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 64} |
| `kind` | {'str': 64} |
| `source` | {'str': 64} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=306 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
