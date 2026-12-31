# sandbox_telemetry_parse — 2026-12-31 13:35:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4726419 lines=6727
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3050 |
| `process_role_sample` | 3050 |
| `store_fuse_start` | 615 |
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
| `chromeBrowserPssKb` | {'int': 3050} |
| `chromeGpuPssKb` | {'int': 3050} |
| `chromeOtherPssKb` | {'int': 3050} |
| `chromeProcesses` | {'int': 3050} |
| `chromeProfiles` | {'int': 3050} |
| `chromeRendererMaxPssKb` | {'int': 3050} |
| `chromeRendererPssKb` | {'int': 3050} |
| `chromeRenderers` | {'int': 3050} |
| `chromeTabs` | {'int': 3050} |
| `chromeTabsProbedProfiles` | {'int': 3050} |
| `chromeUtilityPssKb` | {'int': 3050} |
| `desktopPssKb` | {'int': 3050} |
| `hostPssKb` | {'int': 3050} |
| `initMode` | {'str': 3050} |
| `kind` | {'str': 3050} |
| `memAvailableKb` | {'int': 3050} |
| `memTotalKb` | {'int': 3050} |
| `memoryTuning` | {'bool': 3050} |
| `otherPssKb` | {'int': 3050} |
| `processes` | {'int': 3050} |
| `pssFallbackProcesses` | {'int': 3050} |
| `pssShmemKb` | {'int': 3050} |
| `shmemKb` | {'int': 3050} |
| `systemdProcesses` | {'int': 3050} |
| `systemdPssKb` | {'int': 3050} |
| `tmpfsDevShmKb` | {'int': 3050} |
| `tmpfsOtherKb` | {'int': 3050} |
| `tmpfsRunKb` | {'int': 3050} |
| `tmpfsRunUserKb` | {'int': 3050} |
| `tmpfsTailnetKb` | {'int': 3050} |
| `tmpfsTotalUsedKb` | {'int': 3050} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3050} |
| `boundedLogPssKb` | {'int': 3050} |
| `boxNodeOtherPssKb` | {'int': 3050} |
| `boxSystemPssKb` | {'int': 3050} |
| `cookiePersistPssKb` | {'int': 3050} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3050} |
| `desktopOtherPssKb` | {'int': 3050} |
| `egressTunnelPssKb` | {'int': 3050} |
| `execDaemonPrimaryPssKb` | {'int': 3050} |
| `execDaemonWindowProcesses` | {'int': 3050} |
| `execDaemonWindowPssKb` | {'int': 3050} |
| `exitWatchPssKb` | {'int': 3050} |
| `kind` | {'str': 3050} |
| `memoryTuning` | {'bool': 3050} |
| `memoryWatchPssKb` | {'int': 3050} |
| `picomPssKb` | {'int': 3050} |
| `playwrightServerPssKb` | {'int': 3050} |
| `playwrightWorkerPssKb` | {'int': 3050} |
| `sandHostPssKb` | {'int': 3050} |
| `sessionSyncPssKb` | {'int': 3050} |
| `storeFusePssKb` | {'int': 3050} |
| `supervisorPssKb` | {'int': 3050} |
| `systemdJournaldPssKb` | {'int': 3050} |
| `systemdOtherPssKb` | {'int': 3050} |
| `trustAnchorsPssKb` | {'int': 3050} |
| `uaGovernorPssKb` | {'int': 3050} |
| `unrecognizedNodeProcesses` | {'int': 3050} |
| `unrecognizedNodePssKb` | {'int': 3050} |
| `unrecognizedOtherPssKb` | {'int': 3050} |
| `webBotAuthPssKb` | {'int': 3050} |
| `websockifyPssKb` | {'int': 3050} |
| `windowRouterPssKb` | {'int': 3050} |
| `x11vncPssKb` | {'int': 3050} |
| `xfcePanelPssKb` | {'int': 3050} |
| `xfwm4PssKb` | {'int': 3050} |
| `xvfbPssKb` | {'int': 3050} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 615} |
| `kind` | {'str': 615} |
| `source` | {'str': 615} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3050 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
