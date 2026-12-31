# sandbox_telemetry_parse — 2026-12-31 02:56:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4029070 lines=5735
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2600 |
| `process_role_sample` | 2600 |
| `store_fuse_start` | 523 |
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
| `chromeBrowserPssKb` | {'int': 2600} |
| `chromeGpuPssKb` | {'int': 2600} |
| `chromeOtherPssKb` | {'int': 2600} |
| `chromeProcesses` | {'int': 2600} |
| `chromeProfiles` | {'int': 2600} |
| `chromeRendererMaxPssKb` | {'int': 2600} |
| `chromeRendererPssKb` | {'int': 2600} |
| `chromeRenderers` | {'int': 2600} |
| `chromeTabs` | {'int': 2600} |
| `chromeTabsProbedProfiles` | {'int': 2600} |
| `chromeUtilityPssKb` | {'int': 2600} |
| `desktopPssKb` | {'int': 2600} |
| `hostPssKb` | {'int': 2600} |
| `initMode` | {'str': 2600} |
| `kind` | {'str': 2600} |
| `memAvailableKb` | {'int': 2600} |
| `memTotalKb` | {'int': 2600} |
| `memoryTuning` | {'bool': 2600} |
| `otherPssKb` | {'int': 2600} |
| `processes` | {'int': 2600} |
| `pssFallbackProcesses` | {'int': 2600} |
| `pssShmemKb` | {'int': 2600} |
| `shmemKb` | {'int': 2600} |
| `systemdProcesses` | {'int': 2600} |
| `systemdPssKb` | {'int': 2600} |
| `tmpfsDevShmKb` | {'int': 2600} |
| `tmpfsOtherKb` | {'int': 2600} |
| `tmpfsRunKb` | {'int': 2600} |
| `tmpfsRunUserKb` | {'int': 2600} |
| `tmpfsTailnetKb` | {'int': 2600} |
| `tmpfsTotalUsedKb` | {'int': 2600} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2600} |
| `boundedLogPssKb` | {'int': 2600} |
| `boxNodeOtherPssKb` | {'int': 2600} |
| `boxSystemPssKb` | {'int': 2600} |
| `cookiePersistPssKb` | {'int': 2600} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2600} |
| `desktopOtherPssKb` | {'int': 2600} |
| `egressTunnelPssKb` | {'int': 2600} |
| `execDaemonPrimaryPssKb` | {'int': 2600} |
| `execDaemonWindowProcesses` | {'int': 2600} |
| `execDaemonWindowPssKb` | {'int': 2600} |
| `exitWatchPssKb` | {'int': 2600} |
| `kind` | {'str': 2600} |
| `memoryTuning` | {'bool': 2600} |
| `memoryWatchPssKb` | {'int': 2600} |
| `picomPssKb` | {'int': 2600} |
| `playwrightServerPssKb` | {'int': 2600} |
| `playwrightWorkerPssKb` | {'int': 2600} |
| `sandHostPssKb` | {'int': 2600} |
| `sessionSyncPssKb` | {'int': 2600} |
| `storeFusePssKb` | {'int': 2600} |
| `supervisorPssKb` | {'int': 2600} |
| `systemdJournaldPssKb` | {'int': 2600} |
| `systemdOtherPssKb` | {'int': 2600} |
| `trustAnchorsPssKb` | {'int': 2600} |
| `uaGovernorPssKb` | {'int': 2600} |
| `unrecognizedNodeProcesses` | {'int': 2600} |
| `unrecognizedNodePssKb` | {'int': 2600} |
| `unrecognizedOtherPssKb` | {'int': 2600} |
| `webBotAuthPssKb` | {'int': 2600} |
| `websockifyPssKb` | {'int': 2600} |
| `windowRouterPssKb` | {'int': 2600} |
| `x11vncPssKb` | {'int': 2600} |
| `xfcePanelPssKb` | {'int': 2600} |
| `xfwm4PssKb` | {'int': 2600} |
| `xvfbPssKb` | {'int': 2600} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 523} |
| `kind` | {'str': 523} |
| `source` | {'str': 523} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2600 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
