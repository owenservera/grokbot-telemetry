# sandbox_telemetry_parse — 2026-12-31 09:12:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4428822 lines=6303
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2858 |
| `process_role_sample` | 2858 |
| `store_fuse_start` | 575 |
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
| `chromeBrowserPssKb` | {'int': 2858} |
| `chromeGpuPssKb` | {'int': 2858} |
| `chromeOtherPssKb` | {'int': 2858} |
| `chromeProcesses` | {'int': 2858} |
| `chromeProfiles` | {'int': 2858} |
| `chromeRendererMaxPssKb` | {'int': 2858} |
| `chromeRendererPssKb` | {'int': 2858} |
| `chromeRenderers` | {'int': 2858} |
| `chromeTabs` | {'int': 2858} |
| `chromeTabsProbedProfiles` | {'int': 2858} |
| `chromeUtilityPssKb` | {'int': 2858} |
| `desktopPssKb` | {'int': 2858} |
| `hostPssKb` | {'int': 2858} |
| `initMode` | {'str': 2858} |
| `kind` | {'str': 2858} |
| `memAvailableKb` | {'int': 2858} |
| `memTotalKb` | {'int': 2858} |
| `memoryTuning` | {'bool': 2858} |
| `otherPssKb` | {'int': 2858} |
| `processes` | {'int': 2858} |
| `pssFallbackProcesses` | {'int': 2858} |
| `pssShmemKb` | {'int': 2858} |
| `shmemKb` | {'int': 2858} |
| `systemdProcesses` | {'int': 2858} |
| `systemdPssKb` | {'int': 2858} |
| `tmpfsDevShmKb` | {'int': 2858} |
| `tmpfsOtherKb` | {'int': 2858} |
| `tmpfsRunKb` | {'int': 2858} |
| `tmpfsRunUserKb` | {'int': 2858} |
| `tmpfsTailnetKb` | {'int': 2858} |
| `tmpfsTotalUsedKb` | {'int': 2858} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2858} |
| `boundedLogPssKb` | {'int': 2858} |
| `boxNodeOtherPssKb` | {'int': 2858} |
| `boxSystemPssKb` | {'int': 2858} |
| `cookiePersistPssKb` | {'int': 2858} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2858} |
| `desktopOtherPssKb` | {'int': 2858} |
| `egressTunnelPssKb` | {'int': 2858} |
| `execDaemonPrimaryPssKb` | {'int': 2858} |
| `execDaemonWindowProcesses` | {'int': 2858} |
| `execDaemonWindowPssKb` | {'int': 2858} |
| `exitWatchPssKb` | {'int': 2858} |
| `kind` | {'str': 2858} |
| `memoryTuning` | {'bool': 2858} |
| `memoryWatchPssKb` | {'int': 2858} |
| `picomPssKb` | {'int': 2858} |
| `playwrightServerPssKb` | {'int': 2858} |
| `playwrightWorkerPssKb` | {'int': 2858} |
| `sandHostPssKb` | {'int': 2858} |
| `sessionSyncPssKb` | {'int': 2858} |
| `storeFusePssKb` | {'int': 2858} |
| `supervisorPssKb` | {'int': 2858} |
| `systemdJournaldPssKb` | {'int': 2858} |
| `systemdOtherPssKb` | {'int': 2858} |
| `trustAnchorsPssKb` | {'int': 2858} |
| `uaGovernorPssKb` | {'int': 2858} |
| `unrecognizedNodeProcesses` | {'int': 2858} |
| `unrecognizedNodePssKb` | {'int': 2858} |
| `unrecognizedOtherPssKb` | {'int': 2858} |
| `webBotAuthPssKb` | {'int': 2858} |
| `websockifyPssKb` | {'int': 2858} |
| `windowRouterPssKb` | {'int': 2858} |
| `x11vncPssKb` | {'int': 2858} |
| `xfcePanelPssKb` | {'int': 2858} |
| `xfwm4PssKb` | {'int': 2858} |
| `xvfbPssKb` | {'int': 2858} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 575} |
| `kind` | {'str': 575} |
| `source` | {'str': 575} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2858 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
