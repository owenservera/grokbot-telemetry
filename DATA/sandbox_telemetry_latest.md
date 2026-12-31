# sandbox_telemetry_parse — 2026-12-31 13:09:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4696874 lines=6684
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3031 |
| `process_role_sample` | 3031 |
| `store_fuse_start` | 610 |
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
| `chromeBrowserPssKb` | {'int': 3031} |
| `chromeGpuPssKb` | {'int': 3031} |
| `chromeOtherPssKb` | {'int': 3031} |
| `chromeProcesses` | {'int': 3031} |
| `chromeProfiles` | {'int': 3031} |
| `chromeRendererMaxPssKb` | {'int': 3031} |
| `chromeRendererPssKb` | {'int': 3031} |
| `chromeRenderers` | {'int': 3031} |
| `chromeTabs` | {'int': 3031} |
| `chromeTabsProbedProfiles` | {'int': 3031} |
| `chromeUtilityPssKb` | {'int': 3031} |
| `desktopPssKb` | {'int': 3031} |
| `hostPssKb` | {'int': 3031} |
| `initMode` | {'str': 3031} |
| `kind` | {'str': 3031} |
| `memAvailableKb` | {'int': 3031} |
| `memTotalKb` | {'int': 3031} |
| `memoryTuning` | {'bool': 3031} |
| `otherPssKb` | {'int': 3031} |
| `processes` | {'int': 3031} |
| `pssFallbackProcesses` | {'int': 3031} |
| `pssShmemKb` | {'int': 3031} |
| `shmemKb` | {'int': 3031} |
| `systemdProcesses` | {'int': 3031} |
| `systemdPssKb` | {'int': 3031} |
| `tmpfsDevShmKb` | {'int': 3031} |
| `tmpfsOtherKb` | {'int': 3031} |
| `tmpfsRunKb` | {'int': 3031} |
| `tmpfsRunUserKb` | {'int': 3031} |
| `tmpfsTailnetKb` | {'int': 3031} |
| `tmpfsTotalUsedKb` | {'int': 3031} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3031} |
| `boundedLogPssKb` | {'int': 3031} |
| `boxNodeOtherPssKb` | {'int': 3031} |
| `boxSystemPssKb` | {'int': 3031} |
| `cookiePersistPssKb` | {'int': 3031} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3031} |
| `desktopOtherPssKb` | {'int': 3031} |
| `egressTunnelPssKb` | {'int': 3031} |
| `execDaemonPrimaryPssKb` | {'int': 3031} |
| `execDaemonWindowProcesses` | {'int': 3031} |
| `execDaemonWindowPssKb` | {'int': 3031} |
| `exitWatchPssKb` | {'int': 3031} |
| `kind` | {'str': 3031} |
| `memoryTuning` | {'bool': 3031} |
| `memoryWatchPssKb` | {'int': 3031} |
| `picomPssKb` | {'int': 3031} |
| `playwrightServerPssKb` | {'int': 3031} |
| `playwrightWorkerPssKb` | {'int': 3031} |
| `sandHostPssKb` | {'int': 3031} |
| `sessionSyncPssKb` | {'int': 3031} |
| `storeFusePssKb` | {'int': 3031} |
| `supervisorPssKb` | {'int': 3031} |
| `systemdJournaldPssKb` | {'int': 3031} |
| `systemdOtherPssKb` | {'int': 3031} |
| `trustAnchorsPssKb` | {'int': 3031} |
| `uaGovernorPssKb` | {'int': 3031} |
| `unrecognizedNodeProcesses` | {'int': 3031} |
| `unrecognizedNodePssKb` | {'int': 3031} |
| `unrecognizedOtherPssKb` | {'int': 3031} |
| `webBotAuthPssKb` | {'int': 3031} |
| `websockifyPssKb` | {'int': 3031} |
| `windowRouterPssKb` | {'int': 3031} |
| `x11vncPssKb` | {'int': 3031} |
| `xfcePanelPssKb` | {'int': 3031} |
| `xfwm4PssKb` | {'int': 3031} |
| `xvfbPssKb` | {'int': 3031} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 610} |
| `kind` | {'str': 610} |
| `source` | {'str': 610} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3031 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
