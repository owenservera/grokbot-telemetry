# sandbox_telemetry_parse — 2026-12-31 06:02:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4233451 lines=6024
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2732 |
| `process_role_sample` | 2732 |
| `store_fuse_start` | 548 |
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
| `chromeBrowserPssKb` | {'int': 2732} |
| `chromeGpuPssKb` | {'int': 2732} |
| `chromeOtherPssKb` | {'int': 2732} |
| `chromeProcesses` | {'int': 2732} |
| `chromeProfiles` | {'int': 2732} |
| `chromeRendererMaxPssKb` | {'int': 2732} |
| `chromeRendererPssKb` | {'int': 2732} |
| `chromeRenderers` | {'int': 2732} |
| `chromeTabs` | {'int': 2732} |
| `chromeTabsProbedProfiles` | {'int': 2732} |
| `chromeUtilityPssKb` | {'int': 2732} |
| `desktopPssKb` | {'int': 2732} |
| `hostPssKb` | {'int': 2732} |
| `initMode` | {'str': 2732} |
| `kind` | {'str': 2732} |
| `memAvailableKb` | {'int': 2732} |
| `memTotalKb` | {'int': 2732} |
| `memoryTuning` | {'bool': 2732} |
| `otherPssKb` | {'int': 2732} |
| `processes` | {'int': 2732} |
| `pssFallbackProcesses` | {'int': 2732} |
| `pssShmemKb` | {'int': 2732} |
| `shmemKb` | {'int': 2732} |
| `systemdProcesses` | {'int': 2732} |
| `systemdPssKb` | {'int': 2732} |
| `tmpfsDevShmKb` | {'int': 2732} |
| `tmpfsOtherKb` | {'int': 2732} |
| `tmpfsRunKb` | {'int': 2732} |
| `tmpfsRunUserKb` | {'int': 2732} |
| `tmpfsTailnetKb` | {'int': 2732} |
| `tmpfsTotalUsedKb` | {'int': 2732} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2732} |
| `boundedLogPssKb` | {'int': 2732} |
| `boxNodeOtherPssKb` | {'int': 2732} |
| `boxSystemPssKb` | {'int': 2732} |
| `cookiePersistPssKb` | {'int': 2732} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2732} |
| `desktopOtherPssKb` | {'int': 2732} |
| `egressTunnelPssKb` | {'int': 2732} |
| `execDaemonPrimaryPssKb` | {'int': 2732} |
| `execDaemonWindowProcesses` | {'int': 2732} |
| `execDaemonWindowPssKb` | {'int': 2732} |
| `exitWatchPssKb` | {'int': 2732} |
| `kind` | {'str': 2732} |
| `memoryTuning` | {'bool': 2732} |
| `memoryWatchPssKb` | {'int': 2732} |
| `picomPssKb` | {'int': 2732} |
| `playwrightServerPssKb` | {'int': 2732} |
| `playwrightWorkerPssKb` | {'int': 2732} |
| `sandHostPssKb` | {'int': 2732} |
| `sessionSyncPssKb` | {'int': 2732} |
| `storeFusePssKb` | {'int': 2732} |
| `supervisorPssKb` | {'int': 2732} |
| `systemdJournaldPssKb` | {'int': 2732} |
| `systemdOtherPssKb` | {'int': 2732} |
| `trustAnchorsPssKb` | {'int': 2732} |
| `uaGovernorPssKb` | {'int': 2732} |
| `unrecognizedNodeProcesses` | {'int': 2732} |
| `unrecognizedNodePssKb` | {'int': 2732} |
| `unrecognizedOtherPssKb` | {'int': 2732} |
| `webBotAuthPssKb` | {'int': 2732} |
| `websockifyPssKb` | {'int': 2732} |
| `windowRouterPssKb` | {'int': 2732} |
| `x11vncPssKb` | {'int': 2732} |
| `xfcePanelPssKb` | {'int': 2732} |
| `xfwm4PssKb` | {'int': 2732} |
| `xvfbPssKb` | {'int': 2732} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 548} |
| `kind` | {'str': 548} |
| `source` | {'str': 548} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2732 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
