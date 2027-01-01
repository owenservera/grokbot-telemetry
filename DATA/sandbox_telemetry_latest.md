# sandbox_telemetry_parse — 2027-01-01 04:00:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5634562 lines=8041
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3635 |
| `process_role_sample` | 3635 |
| `store_fuse_start` | 759 |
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
| `chromeBrowserPssKb` | {'int': 3635} |
| `chromeGpuPssKb` | {'int': 3635} |
| `chromeOtherPssKb` | {'int': 3635} |
| `chromeProcesses` | {'int': 3635} |
| `chromeProfiles` | {'int': 3635} |
| `chromeRendererMaxPssKb` | {'int': 3635} |
| `chromeRendererPssKb` | {'int': 3635} |
| `chromeRenderers` | {'int': 3635} |
| `chromeTabs` | {'int': 3635} |
| `chromeTabsProbedProfiles` | {'int': 3635} |
| `chromeUtilityPssKb` | {'int': 3635} |
| `desktopPssKb` | {'int': 3635} |
| `hostPssKb` | {'int': 3635} |
| `initMode` | {'str': 3635} |
| `kind` | {'str': 3635} |
| `memAvailableKb` | {'int': 3635} |
| `memTotalKb` | {'int': 3635} |
| `memoryTuning` | {'bool': 3635} |
| `otherPssKb` | {'int': 3635} |
| `processes` | {'int': 3635} |
| `pssFallbackProcesses` | {'int': 3635} |
| `pssShmemKb` | {'int': 3635} |
| `shmemKb` | {'int': 3635} |
| `systemdProcesses` | {'int': 3635} |
| `systemdPssKb` | {'int': 3635} |
| `tmpfsDevShmKb` | {'int': 3635} |
| `tmpfsOtherKb` | {'int': 3635} |
| `tmpfsRunKb` | {'int': 3635} |
| `tmpfsRunUserKb` | {'int': 3635} |
| `tmpfsTailnetKb` | {'int': 3635} |
| `tmpfsTotalUsedKb` | {'int': 3635} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3635} |
| `boundedLogPssKb` | {'int': 3635} |
| `boxNodeOtherPssKb` | {'int': 3635} |
| `boxSystemPssKb` | {'int': 3635} |
| `cookiePersistPssKb` | {'int': 3635} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3635} |
| `desktopOtherPssKb` | {'int': 3635} |
| `egressTunnelPssKb` | {'int': 3635} |
| `execDaemonPrimaryPssKb` | {'int': 3635} |
| `execDaemonWindowProcesses` | {'int': 3635} |
| `execDaemonWindowPssKb` | {'int': 3635} |
| `exitWatchPssKb` | {'int': 3635} |
| `kind` | {'str': 3635} |
| `memoryTuning` | {'bool': 3635} |
| `memoryWatchPssKb` | {'int': 3635} |
| `picomPssKb` | {'int': 3635} |
| `playwrightServerPssKb` | {'int': 3635} |
| `playwrightWorkerPssKb` | {'int': 3635} |
| `sandHostPssKb` | {'int': 3635} |
| `sessionSyncPssKb` | {'int': 3635} |
| `storeFusePssKb` | {'int': 3635} |
| `supervisorPssKb` | {'int': 3635} |
| `systemdJournaldPssKb` | {'int': 3635} |
| `systemdOtherPssKb` | {'int': 3635} |
| `trustAnchorsPssKb` | {'int': 3635} |
| `uaGovernorPssKb` | {'int': 3635} |
| `unrecognizedNodeProcesses` | {'int': 3635} |
| `unrecognizedNodePssKb` | {'int': 3635} |
| `unrecognizedOtherPssKb` | {'int': 3635} |
| `webBotAuthPssKb` | {'int': 3635} |
| `websockifyPssKb` | {'int': 3635} |
| `windowRouterPssKb` | {'int': 3635} |
| `x11vncPssKb` | {'int': 3635} |
| `xfcePanelPssKb` | {'int': 3635} |
| `xfwm4PssKb` | {'int': 3635} |
| `xvfbPssKb` | {'int': 3635} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 759} |
| `kind` | {'str': 759} |
| `source` | {'str': 759} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3635 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
