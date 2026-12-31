# sandbox_telemetry_parse — 2026-12-31 21:30:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5218892 lines=7444
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3367 |
| `process_role_sample` | 3367 |
| `store_fuse_start` | 698 |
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
| `chromeBrowserPssKb` | {'int': 3367} |
| `chromeGpuPssKb` | {'int': 3367} |
| `chromeOtherPssKb` | {'int': 3367} |
| `chromeProcesses` | {'int': 3367} |
| `chromeProfiles` | {'int': 3367} |
| `chromeRendererMaxPssKb` | {'int': 3367} |
| `chromeRendererPssKb` | {'int': 3367} |
| `chromeRenderers` | {'int': 3367} |
| `chromeTabs` | {'int': 3367} |
| `chromeTabsProbedProfiles` | {'int': 3367} |
| `chromeUtilityPssKb` | {'int': 3367} |
| `desktopPssKb` | {'int': 3367} |
| `hostPssKb` | {'int': 3367} |
| `initMode` | {'str': 3367} |
| `kind` | {'str': 3367} |
| `memAvailableKb` | {'int': 3367} |
| `memTotalKb` | {'int': 3367} |
| `memoryTuning` | {'bool': 3367} |
| `otherPssKb` | {'int': 3367} |
| `processes` | {'int': 3367} |
| `pssFallbackProcesses` | {'int': 3367} |
| `pssShmemKb` | {'int': 3367} |
| `shmemKb` | {'int': 3367} |
| `systemdProcesses` | {'int': 3367} |
| `systemdPssKb` | {'int': 3367} |
| `tmpfsDevShmKb` | {'int': 3367} |
| `tmpfsOtherKb` | {'int': 3367} |
| `tmpfsRunKb` | {'int': 3367} |
| `tmpfsRunUserKb` | {'int': 3367} |
| `tmpfsTailnetKb` | {'int': 3367} |
| `tmpfsTotalUsedKb` | {'int': 3367} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3367} |
| `boundedLogPssKb` | {'int': 3367} |
| `boxNodeOtherPssKb` | {'int': 3367} |
| `boxSystemPssKb` | {'int': 3367} |
| `cookiePersistPssKb` | {'int': 3367} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3367} |
| `desktopOtherPssKb` | {'int': 3367} |
| `egressTunnelPssKb` | {'int': 3367} |
| `execDaemonPrimaryPssKb` | {'int': 3367} |
| `execDaemonWindowProcesses` | {'int': 3367} |
| `execDaemonWindowPssKb` | {'int': 3367} |
| `exitWatchPssKb` | {'int': 3367} |
| `kind` | {'str': 3367} |
| `memoryTuning` | {'bool': 3367} |
| `memoryWatchPssKb` | {'int': 3367} |
| `picomPssKb` | {'int': 3367} |
| `playwrightServerPssKb` | {'int': 3367} |
| `playwrightWorkerPssKb` | {'int': 3367} |
| `sandHostPssKb` | {'int': 3367} |
| `sessionSyncPssKb` | {'int': 3367} |
| `storeFusePssKb` | {'int': 3367} |
| `supervisorPssKb` | {'int': 3367} |
| `systemdJournaldPssKb` | {'int': 3367} |
| `systemdOtherPssKb` | {'int': 3367} |
| `trustAnchorsPssKb` | {'int': 3367} |
| `uaGovernorPssKb` | {'int': 3367} |
| `unrecognizedNodeProcesses` | {'int': 3367} |
| `unrecognizedNodePssKb` | {'int': 3367} |
| `unrecognizedOtherPssKb` | {'int': 3367} |
| `webBotAuthPssKb` | {'int': 3367} |
| `websockifyPssKb` | {'int': 3367} |
| `windowRouterPssKb` | {'int': 3367} |
| `x11vncPssKb` | {'int': 3367} |
| `xfcePanelPssKb` | {'int': 3367} |
| `xfwm4PssKb` | {'int': 3367} |
| `xvfbPssKb` | {'int': 3367} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 698} |
| `kind` | {'str': 698} |
| `source` | {'str': 698} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3367 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
