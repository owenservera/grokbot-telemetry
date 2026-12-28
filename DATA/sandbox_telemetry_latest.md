# sandbox_telemetry_parse — 2026-12-29 00:04:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=665549 lines=956
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 429 |
| `process_role_sample` | 429 |
| `store_fuse_start` | 90 |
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
| `chromeBrowserPssKb` | {'int': 429} |
| `chromeGpuPssKb` | {'int': 429} |
| `chromeOtherPssKb` | {'int': 429} |
| `chromeProcesses` | {'int': 429} |
| `chromeProfiles` | {'int': 429} |
| `chromeRendererMaxPssKb` | {'int': 429} |
| `chromeRendererPssKb` | {'int': 429} |
| `chromeRenderers` | {'int': 429} |
| `chromeTabs` | {'int': 429} |
| `chromeTabsProbedProfiles` | {'int': 429} |
| `chromeUtilityPssKb` | {'int': 429} |
| `desktopPssKb` | {'int': 429} |
| `hostPssKb` | {'int': 429} |
| `initMode` | {'str': 429} |
| `kind` | {'str': 429} |
| `memAvailableKb` | {'int': 429} |
| `memTotalKb` | {'int': 429} |
| `memoryTuning` | {'bool': 429} |
| `otherPssKb` | {'int': 429} |
| `processes` | {'int': 429} |
| `pssFallbackProcesses` | {'int': 429} |
| `pssShmemKb` | {'int': 429} |
| `shmemKb` | {'int': 429} |
| `systemdProcesses` | {'int': 429} |
| `systemdPssKb` | {'int': 429} |
| `tmpfsDevShmKb` | {'int': 429} |
| `tmpfsOtherKb` | {'int': 429} |
| `tmpfsRunKb` | {'int': 429} |
| `tmpfsRunUserKb` | {'int': 429} |
| `tmpfsTailnetKb` | {'int': 429} |
| `tmpfsTotalUsedKb` | {'int': 429} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 429} |
| `boundedLogPssKb` | {'int': 429} |
| `boxNodeOtherPssKb` | {'int': 429} |
| `boxSystemPssKb` | {'int': 429} |
| `cookiePersistPssKb` | {'int': 429} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 429} |
| `desktopOtherPssKb` | {'int': 429} |
| `egressTunnelPssKb` | {'int': 429} |
| `execDaemonPrimaryPssKb` | {'int': 429} |
| `execDaemonWindowProcesses` | {'int': 429} |
| `execDaemonWindowPssKb` | {'int': 429} |
| `exitWatchPssKb` | {'int': 429} |
| `kind` | {'str': 429} |
| `memoryTuning` | {'bool': 429} |
| `memoryWatchPssKb` | {'int': 429} |
| `picomPssKb` | {'int': 429} |
| `playwrightServerPssKb` | {'int': 429} |
| `playwrightWorkerPssKb` | {'int': 429} |
| `sandHostPssKb` | {'int': 429} |
| `sessionSyncPssKb` | {'int': 429} |
| `storeFusePssKb` | {'int': 429} |
| `supervisorPssKb` | {'int': 429} |
| `systemdJournaldPssKb` | {'int': 429} |
| `systemdOtherPssKb` | {'int': 429} |
| `trustAnchorsPssKb` | {'int': 429} |
| `uaGovernorPssKb` | {'int': 429} |
| `unrecognizedNodeProcesses` | {'int': 429} |
| `unrecognizedNodePssKb` | {'int': 429} |
| `unrecognizedOtherPssKb` | {'int': 429} |
| `webBotAuthPssKb` | {'int': 429} |
| `websockifyPssKb` | {'int': 429} |
| `windowRouterPssKb` | {'int': 429} |
| `x11vncPssKb` | {'int': 429} |
| `xfcePanelPssKb` | {'int': 429} |
| `xfwm4PssKb` | {'int': 429} |
| `xvfbPssKb` | {'int': 429} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 90} |
| `kind` | {'str': 90} |
| `source` | {'str': 90} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=429 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
