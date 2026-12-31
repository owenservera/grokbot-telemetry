# sandbox_telemetry_parse — 2026-12-31 10:49:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4541779 lines=6462
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2931 |
| `process_role_sample` | 2931 |
| `store_fuse_start` | 588 |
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
| `chromeBrowserPssKb` | {'int': 2931} |
| `chromeGpuPssKb` | {'int': 2931} |
| `chromeOtherPssKb` | {'int': 2931} |
| `chromeProcesses` | {'int': 2931} |
| `chromeProfiles` | {'int': 2931} |
| `chromeRendererMaxPssKb` | {'int': 2931} |
| `chromeRendererPssKb` | {'int': 2931} |
| `chromeRenderers` | {'int': 2931} |
| `chromeTabs` | {'int': 2931} |
| `chromeTabsProbedProfiles` | {'int': 2931} |
| `chromeUtilityPssKb` | {'int': 2931} |
| `desktopPssKb` | {'int': 2931} |
| `hostPssKb` | {'int': 2931} |
| `initMode` | {'str': 2931} |
| `kind` | {'str': 2931} |
| `memAvailableKb` | {'int': 2931} |
| `memTotalKb` | {'int': 2931} |
| `memoryTuning` | {'bool': 2931} |
| `otherPssKb` | {'int': 2931} |
| `processes` | {'int': 2931} |
| `pssFallbackProcesses` | {'int': 2931} |
| `pssShmemKb` | {'int': 2931} |
| `shmemKb` | {'int': 2931} |
| `systemdProcesses` | {'int': 2931} |
| `systemdPssKb` | {'int': 2931} |
| `tmpfsDevShmKb` | {'int': 2931} |
| `tmpfsOtherKb` | {'int': 2931} |
| `tmpfsRunKb` | {'int': 2931} |
| `tmpfsRunUserKb` | {'int': 2931} |
| `tmpfsTailnetKb` | {'int': 2931} |
| `tmpfsTotalUsedKb` | {'int': 2931} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2931} |
| `boundedLogPssKb` | {'int': 2931} |
| `boxNodeOtherPssKb` | {'int': 2931} |
| `boxSystemPssKb` | {'int': 2931} |
| `cookiePersistPssKb` | {'int': 2931} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2931} |
| `desktopOtherPssKb` | {'int': 2931} |
| `egressTunnelPssKb` | {'int': 2931} |
| `execDaemonPrimaryPssKb` | {'int': 2931} |
| `execDaemonWindowProcesses` | {'int': 2931} |
| `execDaemonWindowPssKb` | {'int': 2931} |
| `exitWatchPssKb` | {'int': 2931} |
| `kind` | {'str': 2931} |
| `memoryTuning` | {'bool': 2931} |
| `memoryWatchPssKb` | {'int': 2931} |
| `picomPssKb` | {'int': 2931} |
| `playwrightServerPssKb` | {'int': 2931} |
| `playwrightWorkerPssKb` | {'int': 2931} |
| `sandHostPssKb` | {'int': 2931} |
| `sessionSyncPssKb` | {'int': 2931} |
| `storeFusePssKb` | {'int': 2931} |
| `supervisorPssKb` | {'int': 2931} |
| `systemdJournaldPssKb` | {'int': 2931} |
| `systemdOtherPssKb` | {'int': 2931} |
| `trustAnchorsPssKb` | {'int': 2931} |
| `uaGovernorPssKb` | {'int': 2931} |
| `unrecognizedNodeProcesses` | {'int': 2931} |
| `unrecognizedNodePssKb` | {'int': 2931} |
| `unrecognizedOtherPssKb` | {'int': 2931} |
| `webBotAuthPssKb` | {'int': 2931} |
| `websockifyPssKb` | {'int': 2931} |
| `windowRouterPssKb` | {'int': 2931} |
| `x11vncPssKb` | {'int': 2931} |
| `xfcePanelPssKb` | {'int': 2931} |
| `xfwm4PssKb` | {'int': 2931} |
| `xvfbPssKb` | {'int': 2931} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 588} |
| `kind` | {'str': 588} |
| `source` | {'str': 588} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2931 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
