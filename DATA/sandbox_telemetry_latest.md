# sandbox_telemetry_parse — 2026-12-29 05:01:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1006269 lines=1436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 649 |
| `process_role_sample` | 649 |
| `store_fuse_start` | 130 |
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
| `chromeBrowserPssKb` | {'int': 649} |
| `chromeGpuPssKb` | {'int': 649} |
| `chromeOtherPssKb` | {'int': 649} |
| `chromeProcesses` | {'int': 649} |
| `chromeProfiles` | {'int': 649} |
| `chromeRendererMaxPssKb` | {'int': 649} |
| `chromeRendererPssKb` | {'int': 649} |
| `chromeRenderers` | {'int': 649} |
| `chromeTabs` | {'int': 649} |
| `chromeTabsProbedProfiles` | {'int': 649} |
| `chromeUtilityPssKb` | {'int': 649} |
| `desktopPssKb` | {'int': 649} |
| `hostPssKb` | {'int': 649} |
| `initMode` | {'str': 649} |
| `kind` | {'str': 649} |
| `memAvailableKb` | {'int': 649} |
| `memTotalKb` | {'int': 649} |
| `memoryTuning` | {'bool': 649} |
| `otherPssKb` | {'int': 649} |
| `processes` | {'int': 649} |
| `pssFallbackProcesses` | {'int': 649} |
| `pssShmemKb` | {'int': 649} |
| `shmemKb` | {'int': 649} |
| `systemdProcesses` | {'int': 649} |
| `systemdPssKb` | {'int': 649} |
| `tmpfsDevShmKb` | {'int': 649} |
| `tmpfsOtherKb` | {'int': 649} |
| `tmpfsRunKb` | {'int': 649} |
| `tmpfsRunUserKb` | {'int': 649} |
| `tmpfsTailnetKb` | {'int': 649} |
| `tmpfsTotalUsedKb` | {'int': 649} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 649} |
| `boundedLogPssKb` | {'int': 649} |
| `boxNodeOtherPssKb` | {'int': 649} |
| `boxSystemPssKb` | {'int': 649} |
| `cookiePersistPssKb` | {'int': 649} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 649} |
| `desktopOtherPssKb` | {'int': 649} |
| `egressTunnelPssKb` | {'int': 649} |
| `execDaemonPrimaryPssKb` | {'int': 649} |
| `execDaemonWindowProcesses` | {'int': 649} |
| `execDaemonWindowPssKb` | {'int': 649} |
| `exitWatchPssKb` | {'int': 649} |
| `kind` | {'str': 649} |
| `memoryTuning` | {'bool': 649} |
| `memoryWatchPssKb` | {'int': 649} |
| `picomPssKb` | {'int': 649} |
| `playwrightServerPssKb` | {'int': 649} |
| `playwrightWorkerPssKb` | {'int': 649} |
| `sandHostPssKb` | {'int': 649} |
| `sessionSyncPssKb` | {'int': 649} |
| `storeFusePssKb` | {'int': 649} |
| `supervisorPssKb` | {'int': 649} |
| `systemdJournaldPssKb` | {'int': 649} |
| `systemdOtherPssKb` | {'int': 649} |
| `trustAnchorsPssKb` | {'int': 649} |
| `uaGovernorPssKb` | {'int': 649} |
| `unrecognizedNodeProcesses` | {'int': 649} |
| `unrecognizedNodePssKb` | {'int': 649} |
| `unrecognizedOtherPssKb` | {'int': 649} |
| `webBotAuthPssKb` | {'int': 649} |
| `websockifyPssKb` | {'int': 649} |
| `windowRouterPssKb` | {'int': 649} |
| `x11vncPssKb` | {'int': 649} |
| `xfcePanelPssKb` | {'int': 649} |
| `xfwm4PssKb` | {'int': 649} |
| `xvfbPssKb` | {'int': 649} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 130} |
| `kind` | {'str': 130} |
| `source` | {'str': 130} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=649 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
