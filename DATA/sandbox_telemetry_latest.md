# sandbox_telemetry_parse — 2026-12-30 06:12:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2682765 lines=3805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1732 |
| `process_role_sample` | 1732 |
| `store_fuse_start` | 333 |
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
| `chromeBrowserPssKb` | {'int': 1732} |
| `chromeGpuPssKb` | {'int': 1732} |
| `chromeOtherPssKb` | {'int': 1732} |
| `chromeProcesses` | {'int': 1732} |
| `chromeProfiles` | {'int': 1732} |
| `chromeRendererMaxPssKb` | {'int': 1732} |
| `chromeRendererPssKb` | {'int': 1732} |
| `chromeRenderers` | {'int': 1732} |
| `chromeTabs` | {'int': 1732} |
| `chromeTabsProbedProfiles` | {'int': 1732} |
| `chromeUtilityPssKb` | {'int': 1732} |
| `desktopPssKb` | {'int': 1732} |
| `hostPssKb` | {'int': 1732} |
| `initMode` | {'str': 1732} |
| `kind` | {'str': 1732} |
| `memAvailableKb` | {'int': 1732} |
| `memTotalKb` | {'int': 1732} |
| `memoryTuning` | {'bool': 1732} |
| `otherPssKb` | {'int': 1732} |
| `processes` | {'int': 1732} |
| `pssFallbackProcesses` | {'int': 1732} |
| `pssShmemKb` | {'int': 1732} |
| `shmemKb` | {'int': 1732} |
| `systemdProcesses` | {'int': 1732} |
| `systemdPssKb` | {'int': 1732} |
| `tmpfsDevShmKb` | {'int': 1732} |
| `tmpfsOtherKb` | {'int': 1732} |
| `tmpfsRunKb` | {'int': 1732} |
| `tmpfsRunUserKb` | {'int': 1732} |
| `tmpfsTailnetKb` | {'int': 1732} |
| `tmpfsTotalUsedKb` | {'int': 1732} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1732} |
| `boundedLogPssKb` | {'int': 1732} |
| `boxNodeOtherPssKb` | {'int': 1732} |
| `boxSystemPssKb` | {'int': 1732} |
| `cookiePersistPssKb` | {'int': 1732} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1732} |
| `desktopOtherPssKb` | {'int': 1732} |
| `egressTunnelPssKb` | {'int': 1732} |
| `execDaemonPrimaryPssKb` | {'int': 1732} |
| `execDaemonWindowProcesses` | {'int': 1732} |
| `execDaemonWindowPssKb` | {'int': 1732} |
| `exitWatchPssKb` | {'int': 1732} |
| `kind` | {'str': 1732} |
| `memoryTuning` | {'bool': 1732} |
| `memoryWatchPssKb` | {'int': 1732} |
| `picomPssKb` | {'int': 1732} |
| `playwrightServerPssKb` | {'int': 1732} |
| `playwrightWorkerPssKb` | {'int': 1732} |
| `sandHostPssKb` | {'int': 1732} |
| `sessionSyncPssKb` | {'int': 1732} |
| `storeFusePssKb` | {'int': 1732} |
| `supervisorPssKb` | {'int': 1732} |
| `systemdJournaldPssKb` | {'int': 1732} |
| `systemdOtherPssKb` | {'int': 1732} |
| `trustAnchorsPssKb` | {'int': 1732} |
| `uaGovernorPssKb` | {'int': 1732} |
| `unrecognizedNodeProcesses` | {'int': 1732} |
| `unrecognizedNodePssKb` | {'int': 1732} |
| `unrecognizedOtherPssKb` | {'int': 1732} |
| `webBotAuthPssKb` | {'int': 1732} |
| `websockifyPssKb` | {'int': 1732} |
| `windowRouterPssKb` | {'int': 1732} |
| `x11vncPssKb` | {'int': 1732} |
| `xfcePanelPssKb` | {'int': 1732} |
| `xfwm4PssKb` | {'int': 1732} |
| `xvfbPssKb` | {'int': 1732} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1732 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
