# sandbox_telemetry_parse — 2026-12-31 13:31:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4723273 lines=6722
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3048 |
| `process_role_sample` | 3048 |
| `store_fuse_start` | 614 |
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
| `chromeBrowserPssKb` | {'int': 3048} |
| `chromeGpuPssKb` | {'int': 3048} |
| `chromeOtherPssKb` | {'int': 3048} |
| `chromeProcesses` | {'int': 3048} |
| `chromeProfiles` | {'int': 3048} |
| `chromeRendererMaxPssKb` | {'int': 3048} |
| `chromeRendererPssKb` | {'int': 3048} |
| `chromeRenderers` | {'int': 3048} |
| `chromeTabs` | {'int': 3048} |
| `chromeTabsProbedProfiles` | {'int': 3048} |
| `chromeUtilityPssKb` | {'int': 3048} |
| `desktopPssKb` | {'int': 3048} |
| `hostPssKb` | {'int': 3048} |
| `initMode` | {'str': 3048} |
| `kind` | {'str': 3048} |
| `memAvailableKb` | {'int': 3048} |
| `memTotalKb` | {'int': 3048} |
| `memoryTuning` | {'bool': 3048} |
| `otherPssKb` | {'int': 3048} |
| `processes` | {'int': 3048} |
| `pssFallbackProcesses` | {'int': 3048} |
| `pssShmemKb` | {'int': 3048} |
| `shmemKb` | {'int': 3048} |
| `systemdProcesses` | {'int': 3048} |
| `systemdPssKb` | {'int': 3048} |
| `tmpfsDevShmKb` | {'int': 3048} |
| `tmpfsOtherKb` | {'int': 3048} |
| `tmpfsRunKb` | {'int': 3048} |
| `tmpfsRunUserKb` | {'int': 3048} |
| `tmpfsTailnetKb` | {'int': 3048} |
| `tmpfsTotalUsedKb` | {'int': 3048} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3048} |
| `boundedLogPssKb` | {'int': 3048} |
| `boxNodeOtherPssKb` | {'int': 3048} |
| `boxSystemPssKb` | {'int': 3048} |
| `cookiePersistPssKb` | {'int': 3048} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3048} |
| `desktopOtherPssKb` | {'int': 3048} |
| `egressTunnelPssKb` | {'int': 3048} |
| `execDaemonPrimaryPssKb` | {'int': 3048} |
| `execDaemonWindowProcesses` | {'int': 3048} |
| `execDaemonWindowPssKb` | {'int': 3048} |
| `exitWatchPssKb` | {'int': 3048} |
| `kind` | {'str': 3048} |
| `memoryTuning` | {'bool': 3048} |
| `memoryWatchPssKb` | {'int': 3048} |
| `picomPssKb` | {'int': 3048} |
| `playwrightServerPssKb` | {'int': 3048} |
| `playwrightWorkerPssKb` | {'int': 3048} |
| `sandHostPssKb` | {'int': 3048} |
| `sessionSyncPssKb` | {'int': 3048} |
| `storeFusePssKb` | {'int': 3048} |
| `supervisorPssKb` | {'int': 3048} |
| `systemdJournaldPssKb` | {'int': 3048} |
| `systemdOtherPssKb` | {'int': 3048} |
| `trustAnchorsPssKb` | {'int': 3048} |
| `uaGovernorPssKb` | {'int': 3048} |
| `unrecognizedNodeProcesses` | {'int': 3048} |
| `unrecognizedNodePssKb` | {'int': 3048} |
| `unrecognizedOtherPssKb` | {'int': 3048} |
| `webBotAuthPssKb` | {'int': 3048} |
| `websockifyPssKb` | {'int': 3048} |
| `windowRouterPssKb` | {'int': 3048} |
| `x11vncPssKb` | {'int': 3048} |
| `xfcePanelPssKb` | {'int': 3048} |
| `xfwm4PssKb` | {'int': 3048} |
| `xvfbPssKb` | {'int': 3048} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 614} |
| `kind` | {'str': 614} |
| `source` | {'str': 614} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3048 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
