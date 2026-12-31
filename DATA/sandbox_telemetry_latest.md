# sandbox_telemetry_parse — 2026-12-31 22:44:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5296413 lines=7555
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3417 |
| `process_role_sample` | 3417 |
| `store_fuse_start` | 709 |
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
| `chromeBrowserPssKb` | {'int': 3417} |
| `chromeGpuPssKb` | {'int': 3417} |
| `chromeOtherPssKb` | {'int': 3417} |
| `chromeProcesses` | {'int': 3417} |
| `chromeProfiles` | {'int': 3417} |
| `chromeRendererMaxPssKb` | {'int': 3417} |
| `chromeRendererPssKb` | {'int': 3417} |
| `chromeRenderers` | {'int': 3417} |
| `chromeTabs` | {'int': 3417} |
| `chromeTabsProbedProfiles` | {'int': 3417} |
| `chromeUtilityPssKb` | {'int': 3417} |
| `desktopPssKb` | {'int': 3417} |
| `hostPssKb` | {'int': 3417} |
| `initMode` | {'str': 3417} |
| `kind` | {'str': 3417} |
| `memAvailableKb` | {'int': 3417} |
| `memTotalKb` | {'int': 3417} |
| `memoryTuning` | {'bool': 3417} |
| `otherPssKb` | {'int': 3417} |
| `processes` | {'int': 3417} |
| `pssFallbackProcesses` | {'int': 3417} |
| `pssShmemKb` | {'int': 3417} |
| `shmemKb` | {'int': 3417} |
| `systemdProcesses` | {'int': 3417} |
| `systemdPssKb` | {'int': 3417} |
| `tmpfsDevShmKb` | {'int': 3417} |
| `tmpfsOtherKb` | {'int': 3417} |
| `tmpfsRunKb` | {'int': 3417} |
| `tmpfsRunUserKb` | {'int': 3417} |
| `tmpfsTailnetKb` | {'int': 3417} |
| `tmpfsTotalUsedKb` | {'int': 3417} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3417} |
| `boundedLogPssKb` | {'int': 3417} |
| `boxNodeOtherPssKb` | {'int': 3417} |
| `boxSystemPssKb` | {'int': 3417} |
| `cookiePersistPssKb` | {'int': 3417} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3417} |
| `desktopOtherPssKb` | {'int': 3417} |
| `egressTunnelPssKb` | {'int': 3417} |
| `execDaemonPrimaryPssKb` | {'int': 3417} |
| `execDaemonWindowProcesses` | {'int': 3417} |
| `execDaemonWindowPssKb` | {'int': 3417} |
| `exitWatchPssKb` | {'int': 3417} |
| `kind` | {'str': 3417} |
| `memoryTuning` | {'bool': 3417} |
| `memoryWatchPssKb` | {'int': 3417} |
| `picomPssKb` | {'int': 3417} |
| `playwrightServerPssKb` | {'int': 3417} |
| `playwrightWorkerPssKb` | {'int': 3417} |
| `sandHostPssKb` | {'int': 3417} |
| `sessionSyncPssKb` | {'int': 3417} |
| `storeFusePssKb` | {'int': 3417} |
| `supervisorPssKb` | {'int': 3417} |
| `systemdJournaldPssKb` | {'int': 3417} |
| `systemdOtherPssKb` | {'int': 3417} |
| `trustAnchorsPssKb` | {'int': 3417} |
| `uaGovernorPssKb` | {'int': 3417} |
| `unrecognizedNodeProcesses` | {'int': 3417} |
| `unrecognizedNodePssKb` | {'int': 3417} |
| `unrecognizedOtherPssKb` | {'int': 3417} |
| `webBotAuthPssKb` | {'int': 3417} |
| `websockifyPssKb` | {'int': 3417} |
| `windowRouterPssKb` | {'int': 3417} |
| `x11vncPssKb` | {'int': 3417} |
| `xfcePanelPssKb` | {'int': 3417} |
| `xfwm4PssKb` | {'int': 3417} |
| `xvfbPssKb` | {'int': 3417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 709} |
| `kind` | {'str': 709} |
| `source` | {'str': 709} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3417 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
