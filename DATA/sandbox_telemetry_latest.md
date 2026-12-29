# sandbox_telemetry_parse — 2026-12-29 09:29:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1292515 lines=1839
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 834 |
| `process_role_sample` | 834 |
| `store_fuse_start` | 163 |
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
| `chromeBrowserPssKb` | {'int': 834} |
| `chromeGpuPssKb` | {'int': 834} |
| `chromeOtherPssKb` | {'int': 834} |
| `chromeProcesses` | {'int': 834} |
| `chromeProfiles` | {'int': 834} |
| `chromeRendererMaxPssKb` | {'int': 834} |
| `chromeRendererPssKb` | {'int': 834} |
| `chromeRenderers` | {'int': 834} |
| `chromeTabs` | {'int': 834} |
| `chromeTabsProbedProfiles` | {'int': 834} |
| `chromeUtilityPssKb` | {'int': 834} |
| `desktopPssKb` | {'int': 834} |
| `hostPssKb` | {'int': 834} |
| `initMode` | {'str': 834} |
| `kind` | {'str': 834} |
| `memAvailableKb` | {'int': 834} |
| `memTotalKb` | {'int': 834} |
| `memoryTuning` | {'bool': 834} |
| `otherPssKb` | {'int': 834} |
| `processes` | {'int': 834} |
| `pssFallbackProcesses` | {'int': 834} |
| `pssShmemKb` | {'int': 834} |
| `shmemKb` | {'int': 834} |
| `systemdProcesses` | {'int': 834} |
| `systemdPssKb` | {'int': 834} |
| `tmpfsDevShmKb` | {'int': 834} |
| `tmpfsOtherKb` | {'int': 834} |
| `tmpfsRunKb` | {'int': 834} |
| `tmpfsRunUserKb` | {'int': 834} |
| `tmpfsTailnetKb` | {'int': 834} |
| `tmpfsTotalUsedKb` | {'int': 834} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 834} |
| `boundedLogPssKb` | {'int': 834} |
| `boxNodeOtherPssKb` | {'int': 834} |
| `boxSystemPssKb` | {'int': 834} |
| `cookiePersistPssKb` | {'int': 834} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 834} |
| `desktopOtherPssKb` | {'int': 834} |
| `egressTunnelPssKb` | {'int': 834} |
| `execDaemonPrimaryPssKb` | {'int': 834} |
| `execDaemonWindowProcesses` | {'int': 834} |
| `execDaemonWindowPssKb` | {'int': 834} |
| `exitWatchPssKb` | {'int': 834} |
| `kind` | {'str': 834} |
| `memoryTuning` | {'bool': 834} |
| `memoryWatchPssKb` | {'int': 834} |
| `picomPssKb` | {'int': 834} |
| `playwrightServerPssKb` | {'int': 834} |
| `playwrightWorkerPssKb` | {'int': 834} |
| `sandHostPssKb` | {'int': 834} |
| `sessionSyncPssKb` | {'int': 834} |
| `storeFusePssKb` | {'int': 834} |
| `supervisorPssKb` | {'int': 834} |
| `systemdJournaldPssKb` | {'int': 834} |
| `systemdOtherPssKb` | {'int': 834} |
| `trustAnchorsPssKb` | {'int': 834} |
| `uaGovernorPssKb` | {'int': 834} |
| `unrecognizedNodeProcesses` | {'int': 834} |
| `unrecognizedNodePssKb` | {'int': 834} |
| `unrecognizedOtherPssKb` | {'int': 834} |
| `webBotAuthPssKb` | {'int': 834} |
| `websockifyPssKb` | {'int': 834} |
| `windowRouterPssKb` | {'int': 834} |
| `x11vncPssKb` | {'int': 834} |
| `xfcePanelPssKb` | {'int': 834} |
| `xfwm4PssKb` | {'int': 834} |
| `xvfbPssKb` | {'int': 834} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 163} |
| `kind` | {'str': 163} |
| `source` | {'str': 163} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=834 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
