# sandbox_telemetry_parse — 2026-12-30 21:04:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3645632 lines=5181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2353 |
| `process_role_sample` | 2353 |
| `store_fuse_start` | 465 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2353} |
| `chromeGpuPssKb` | {'int': 2353} |
| `chromeOtherPssKb` | {'int': 2353} |
| `chromeProcesses` | {'int': 2353} |
| `chromeProfiles` | {'int': 2353} |
| `chromeRendererMaxPssKb` | {'int': 2353} |
| `chromeRendererPssKb` | {'int': 2353} |
| `chromeRenderers` | {'int': 2353} |
| `chromeTabs` | {'int': 2353} |
| `chromeTabsProbedProfiles` | {'int': 2353} |
| `chromeUtilityPssKb` | {'int': 2353} |
| `desktopPssKb` | {'int': 2353} |
| `hostPssKb` | {'int': 2353} |
| `initMode` | {'str': 2353} |
| `kind` | {'str': 2353} |
| `memAvailableKb` | {'int': 2353} |
| `memTotalKb` | {'int': 2353} |
| `memoryTuning` | {'bool': 2353} |
| `otherPssKb` | {'int': 2353} |
| `processes` | {'int': 2353} |
| `pssFallbackProcesses` | {'int': 2353} |
| `pssShmemKb` | {'int': 2353} |
| `shmemKb` | {'int': 2353} |
| `systemdProcesses` | {'int': 2353} |
| `systemdPssKb` | {'int': 2353} |
| `tmpfsDevShmKb` | {'int': 2353} |
| `tmpfsOtherKb` | {'int': 2353} |
| `tmpfsRunKb` | {'int': 2353} |
| `tmpfsRunUserKb` | {'int': 2353} |
| `tmpfsTailnetKb` | {'int': 2353} |
| `tmpfsTotalUsedKb` | {'int': 2353} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2353} |
| `boundedLogPssKb` | {'int': 2353} |
| `boxNodeOtherPssKb` | {'int': 2353} |
| `boxSystemPssKb` | {'int': 2353} |
| `cookiePersistPssKb` | {'int': 2353} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2353} |
| `desktopOtherPssKb` | {'int': 2353} |
| `egressTunnelPssKb` | {'int': 2353} |
| `execDaemonPrimaryPssKb` | {'int': 2353} |
| `execDaemonWindowProcesses` | {'int': 2353} |
| `execDaemonWindowPssKb` | {'int': 2353} |
| `exitWatchPssKb` | {'int': 2353} |
| `kind` | {'str': 2353} |
| `memoryTuning` | {'bool': 2353} |
| `memoryWatchPssKb` | {'int': 2353} |
| `picomPssKb` | {'int': 2353} |
| `playwrightServerPssKb` | {'int': 2353} |
| `playwrightWorkerPssKb` | {'int': 2353} |
| `sandHostPssKb` | {'int': 2353} |
| `sessionSyncPssKb` | {'int': 2353} |
| `storeFusePssKb` | {'int': 2353} |
| `supervisorPssKb` | {'int': 2353} |
| `systemdJournaldPssKb` | {'int': 2353} |
| `systemdOtherPssKb` | {'int': 2353} |
| `trustAnchorsPssKb` | {'int': 2353} |
| `uaGovernorPssKb` | {'int': 2353} |
| `unrecognizedNodeProcesses` | {'int': 2353} |
| `unrecognizedNodePssKb` | {'int': 2353} |
| `unrecognizedOtherPssKb` | {'int': 2353} |
| `webBotAuthPssKb` | {'int': 2353} |
| `websockifyPssKb` | {'int': 2353} |
| `windowRouterPssKb` | {'int': 2353} |
| `x11vncPssKb` | {'int': 2353} |
| `xfcePanelPssKb` | {'int': 2353} |
| `xfwm4PssKb` | {'int': 2353} |
| `xvfbPssKb` | {'int': 2353} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 465} |
| `kind` | {'str': 465} |
| `source` | {'str': 465} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2353 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
