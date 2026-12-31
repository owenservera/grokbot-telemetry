# sandbox_telemetry_parse — 2026-12-31 02:17:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3990027 lines=5676
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2575 |
| `process_role_sample` | 2575 |
| `store_fuse_start` | 514 |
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
| `chromeBrowserPssKb` | {'int': 2575} |
| `chromeGpuPssKb` | {'int': 2575} |
| `chromeOtherPssKb` | {'int': 2575} |
| `chromeProcesses` | {'int': 2575} |
| `chromeProfiles` | {'int': 2575} |
| `chromeRendererMaxPssKb` | {'int': 2575} |
| `chromeRendererPssKb` | {'int': 2575} |
| `chromeRenderers` | {'int': 2575} |
| `chromeTabs` | {'int': 2575} |
| `chromeTabsProbedProfiles` | {'int': 2575} |
| `chromeUtilityPssKb` | {'int': 2575} |
| `desktopPssKb` | {'int': 2575} |
| `hostPssKb` | {'int': 2575} |
| `initMode` | {'str': 2575} |
| `kind` | {'str': 2575} |
| `memAvailableKb` | {'int': 2575} |
| `memTotalKb` | {'int': 2575} |
| `memoryTuning` | {'bool': 2575} |
| `otherPssKb` | {'int': 2575} |
| `processes` | {'int': 2575} |
| `pssFallbackProcesses` | {'int': 2575} |
| `pssShmemKb` | {'int': 2575} |
| `shmemKb` | {'int': 2575} |
| `systemdProcesses` | {'int': 2575} |
| `systemdPssKb` | {'int': 2575} |
| `tmpfsDevShmKb` | {'int': 2575} |
| `tmpfsOtherKb` | {'int': 2575} |
| `tmpfsRunKb` | {'int': 2575} |
| `tmpfsRunUserKb` | {'int': 2575} |
| `tmpfsTailnetKb` | {'int': 2575} |
| `tmpfsTotalUsedKb` | {'int': 2575} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2575} |
| `boundedLogPssKb` | {'int': 2575} |
| `boxNodeOtherPssKb` | {'int': 2575} |
| `boxSystemPssKb` | {'int': 2575} |
| `cookiePersistPssKb` | {'int': 2575} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2575} |
| `desktopOtherPssKb` | {'int': 2575} |
| `egressTunnelPssKb` | {'int': 2575} |
| `execDaemonPrimaryPssKb` | {'int': 2575} |
| `execDaemonWindowProcesses` | {'int': 2575} |
| `execDaemonWindowPssKb` | {'int': 2575} |
| `exitWatchPssKb` | {'int': 2575} |
| `kind` | {'str': 2575} |
| `memoryTuning` | {'bool': 2575} |
| `memoryWatchPssKb` | {'int': 2575} |
| `picomPssKb` | {'int': 2575} |
| `playwrightServerPssKb` | {'int': 2575} |
| `playwrightWorkerPssKb` | {'int': 2575} |
| `sandHostPssKb` | {'int': 2575} |
| `sessionSyncPssKb` | {'int': 2575} |
| `storeFusePssKb` | {'int': 2575} |
| `supervisorPssKb` | {'int': 2575} |
| `systemdJournaldPssKb` | {'int': 2575} |
| `systemdOtherPssKb` | {'int': 2575} |
| `trustAnchorsPssKb` | {'int': 2575} |
| `uaGovernorPssKb` | {'int': 2575} |
| `unrecognizedNodeProcesses` | {'int': 2575} |
| `unrecognizedNodePssKb` | {'int': 2575} |
| `unrecognizedOtherPssKb` | {'int': 2575} |
| `webBotAuthPssKb` | {'int': 2575} |
| `websockifyPssKb` | {'int': 2575} |
| `windowRouterPssKb` | {'int': 2575} |
| `x11vncPssKb` | {'int': 2575} |
| `xfcePanelPssKb` | {'int': 2575} |
| `xfwm4PssKb` | {'int': 2575} |
| `xvfbPssKb` | {'int': 2575} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 514} |
| `kind` | {'str': 514} |
| `source` | {'str': 514} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2575 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
