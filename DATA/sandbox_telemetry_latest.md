# sandbox_telemetry_parse — 2026-12-29 22:18:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2144311 lines=3048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1384 |
| `process_role_sample` | 1384 |
| `store_fuse_start` | 272 |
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
| `chromeBrowserPssKb` | {'int': 1384} |
| `chromeGpuPssKb` | {'int': 1384} |
| `chromeOtherPssKb` | {'int': 1384} |
| `chromeProcesses` | {'int': 1384} |
| `chromeProfiles` | {'int': 1384} |
| `chromeRendererMaxPssKb` | {'int': 1384} |
| `chromeRendererPssKb` | {'int': 1384} |
| `chromeRenderers` | {'int': 1384} |
| `chromeTabs` | {'int': 1384} |
| `chromeTabsProbedProfiles` | {'int': 1384} |
| `chromeUtilityPssKb` | {'int': 1384} |
| `desktopPssKb` | {'int': 1384} |
| `hostPssKb` | {'int': 1384} |
| `initMode` | {'str': 1384} |
| `kind` | {'str': 1384} |
| `memAvailableKb` | {'int': 1384} |
| `memTotalKb` | {'int': 1384} |
| `memoryTuning` | {'bool': 1384} |
| `otherPssKb` | {'int': 1384} |
| `processes` | {'int': 1384} |
| `pssFallbackProcesses` | {'int': 1384} |
| `pssShmemKb` | {'int': 1384} |
| `shmemKb` | {'int': 1384} |
| `systemdProcesses` | {'int': 1384} |
| `systemdPssKb` | {'int': 1384} |
| `tmpfsDevShmKb` | {'int': 1384} |
| `tmpfsOtherKb` | {'int': 1384} |
| `tmpfsRunKb` | {'int': 1384} |
| `tmpfsRunUserKb` | {'int': 1384} |
| `tmpfsTailnetKb` | {'int': 1384} |
| `tmpfsTotalUsedKb` | {'int': 1384} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1384} |
| `boundedLogPssKb` | {'int': 1384} |
| `boxNodeOtherPssKb` | {'int': 1384} |
| `boxSystemPssKb` | {'int': 1384} |
| `cookiePersistPssKb` | {'int': 1384} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1384} |
| `desktopOtherPssKb` | {'int': 1384} |
| `egressTunnelPssKb` | {'int': 1384} |
| `execDaemonPrimaryPssKb` | {'int': 1384} |
| `execDaemonWindowProcesses` | {'int': 1384} |
| `execDaemonWindowPssKb` | {'int': 1384} |
| `exitWatchPssKb` | {'int': 1384} |
| `kind` | {'str': 1384} |
| `memoryTuning` | {'bool': 1384} |
| `memoryWatchPssKb` | {'int': 1384} |
| `picomPssKb` | {'int': 1384} |
| `playwrightServerPssKb` | {'int': 1384} |
| `playwrightWorkerPssKb` | {'int': 1384} |
| `sandHostPssKb` | {'int': 1384} |
| `sessionSyncPssKb` | {'int': 1384} |
| `storeFusePssKb` | {'int': 1384} |
| `supervisorPssKb` | {'int': 1384} |
| `systemdJournaldPssKb` | {'int': 1384} |
| `systemdOtherPssKb` | {'int': 1384} |
| `trustAnchorsPssKb` | {'int': 1384} |
| `uaGovernorPssKb` | {'int': 1384} |
| `unrecognizedNodeProcesses` | {'int': 1384} |
| `unrecognizedNodePssKb` | {'int': 1384} |
| `unrecognizedOtherPssKb` | {'int': 1384} |
| `webBotAuthPssKb` | {'int': 1384} |
| `websockifyPssKb` | {'int': 1384} |
| `windowRouterPssKb` | {'int': 1384} |
| `x11vncPssKb` | {'int': 1384} |
| `xfcePanelPssKb` | {'int': 1384} |
| `xfwm4PssKb` | {'int': 1384} |
| `xvfbPssKb` | {'int': 1384} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 272} |
| `kind` | {'str': 272} |
| `source` | {'str': 272} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1384 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
