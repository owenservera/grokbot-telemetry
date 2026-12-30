# sandbox_telemetry_parse — 2026-12-30 03:12:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2464875 lines=3502
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1591 |
| `process_role_sample` | 1591 |
| `store_fuse_start` | 312 |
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
| `chromeBrowserPssKb` | {'int': 1591} |
| `chromeGpuPssKb` | {'int': 1591} |
| `chromeOtherPssKb` | {'int': 1591} |
| `chromeProcesses` | {'int': 1591} |
| `chromeProfiles` | {'int': 1591} |
| `chromeRendererMaxPssKb` | {'int': 1591} |
| `chromeRendererPssKb` | {'int': 1591} |
| `chromeRenderers` | {'int': 1591} |
| `chromeTabs` | {'int': 1591} |
| `chromeTabsProbedProfiles` | {'int': 1591} |
| `chromeUtilityPssKb` | {'int': 1591} |
| `desktopPssKb` | {'int': 1591} |
| `hostPssKb` | {'int': 1591} |
| `initMode` | {'str': 1591} |
| `kind` | {'str': 1591} |
| `memAvailableKb` | {'int': 1591} |
| `memTotalKb` | {'int': 1591} |
| `memoryTuning` | {'bool': 1591} |
| `otherPssKb` | {'int': 1591} |
| `processes` | {'int': 1591} |
| `pssFallbackProcesses` | {'int': 1591} |
| `pssShmemKb` | {'int': 1591} |
| `shmemKb` | {'int': 1591} |
| `systemdProcesses` | {'int': 1591} |
| `systemdPssKb` | {'int': 1591} |
| `tmpfsDevShmKb` | {'int': 1591} |
| `tmpfsOtherKb` | {'int': 1591} |
| `tmpfsRunKb` | {'int': 1591} |
| `tmpfsRunUserKb` | {'int': 1591} |
| `tmpfsTailnetKb` | {'int': 1591} |
| `tmpfsTotalUsedKb` | {'int': 1591} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1591} |
| `boundedLogPssKb` | {'int': 1591} |
| `boxNodeOtherPssKb` | {'int': 1591} |
| `boxSystemPssKb` | {'int': 1591} |
| `cookiePersistPssKb` | {'int': 1591} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1591} |
| `desktopOtherPssKb` | {'int': 1591} |
| `egressTunnelPssKb` | {'int': 1591} |
| `execDaemonPrimaryPssKb` | {'int': 1591} |
| `execDaemonWindowProcesses` | {'int': 1591} |
| `execDaemonWindowPssKb` | {'int': 1591} |
| `exitWatchPssKb` | {'int': 1591} |
| `kind` | {'str': 1591} |
| `memoryTuning` | {'bool': 1591} |
| `memoryWatchPssKb` | {'int': 1591} |
| `picomPssKb` | {'int': 1591} |
| `playwrightServerPssKb` | {'int': 1591} |
| `playwrightWorkerPssKb` | {'int': 1591} |
| `sandHostPssKb` | {'int': 1591} |
| `sessionSyncPssKb` | {'int': 1591} |
| `storeFusePssKb` | {'int': 1591} |
| `supervisorPssKb` | {'int': 1591} |
| `systemdJournaldPssKb` | {'int': 1591} |
| `systemdOtherPssKb` | {'int': 1591} |
| `trustAnchorsPssKb` | {'int': 1591} |
| `uaGovernorPssKb` | {'int': 1591} |
| `unrecognizedNodeProcesses` | {'int': 1591} |
| `unrecognizedNodePssKb` | {'int': 1591} |
| `unrecognizedOtherPssKb` | {'int': 1591} |
| `webBotAuthPssKb` | {'int': 1591} |
| `websockifyPssKb` | {'int': 1591} |
| `windowRouterPssKb` | {'int': 1591} |
| `x11vncPssKb` | {'int': 1591} |
| `xfcePanelPssKb` | {'int': 1591} |
| `xfwm4PssKb` | {'int': 1591} |
| `xvfbPssKb` | {'int': 1591} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 312} |
| `kind` | {'str': 312} |
| `source` | {'str': 312} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1591 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
