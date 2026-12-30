# sandbox_telemetry_parse — 2026-12-30 13:25:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3157058 lines=4481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2038 |
| `process_role_sample` | 2038 |
| `store_fuse_start` | 397 |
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
| `chromeBrowserPssKb` | {'int': 2038} |
| `chromeGpuPssKb` | {'int': 2038} |
| `chromeOtherPssKb` | {'int': 2038} |
| `chromeProcesses` | {'int': 2038} |
| `chromeProfiles` | {'int': 2038} |
| `chromeRendererMaxPssKb` | {'int': 2038} |
| `chromeRendererPssKb` | {'int': 2038} |
| `chromeRenderers` | {'int': 2038} |
| `chromeTabs` | {'int': 2038} |
| `chromeTabsProbedProfiles` | {'int': 2038} |
| `chromeUtilityPssKb` | {'int': 2038} |
| `desktopPssKb` | {'int': 2038} |
| `hostPssKb` | {'int': 2038} |
| `initMode` | {'str': 2038} |
| `kind` | {'str': 2038} |
| `memAvailableKb` | {'int': 2038} |
| `memTotalKb` | {'int': 2038} |
| `memoryTuning` | {'bool': 2038} |
| `otherPssKb` | {'int': 2038} |
| `processes` | {'int': 2038} |
| `pssFallbackProcesses` | {'int': 2038} |
| `pssShmemKb` | {'int': 2038} |
| `shmemKb` | {'int': 2038} |
| `systemdProcesses` | {'int': 2038} |
| `systemdPssKb` | {'int': 2038} |
| `tmpfsDevShmKb` | {'int': 2038} |
| `tmpfsOtherKb` | {'int': 2038} |
| `tmpfsRunKb` | {'int': 2038} |
| `tmpfsRunUserKb` | {'int': 2038} |
| `tmpfsTailnetKb` | {'int': 2038} |
| `tmpfsTotalUsedKb` | {'int': 2038} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2038} |
| `boundedLogPssKb` | {'int': 2038} |
| `boxNodeOtherPssKb` | {'int': 2038} |
| `boxSystemPssKb` | {'int': 2038} |
| `cookiePersistPssKb` | {'int': 2038} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2038} |
| `desktopOtherPssKb` | {'int': 2038} |
| `egressTunnelPssKb` | {'int': 2038} |
| `execDaemonPrimaryPssKb` | {'int': 2038} |
| `execDaemonWindowProcesses` | {'int': 2038} |
| `execDaemonWindowPssKb` | {'int': 2038} |
| `exitWatchPssKb` | {'int': 2038} |
| `kind` | {'str': 2038} |
| `memoryTuning` | {'bool': 2038} |
| `memoryWatchPssKb` | {'int': 2038} |
| `picomPssKb` | {'int': 2038} |
| `playwrightServerPssKb` | {'int': 2038} |
| `playwrightWorkerPssKb` | {'int': 2038} |
| `sandHostPssKb` | {'int': 2038} |
| `sessionSyncPssKb` | {'int': 2038} |
| `storeFusePssKb` | {'int': 2038} |
| `supervisorPssKb` | {'int': 2038} |
| `systemdJournaldPssKb` | {'int': 2038} |
| `systemdOtherPssKb` | {'int': 2038} |
| `trustAnchorsPssKb` | {'int': 2038} |
| `uaGovernorPssKb` | {'int': 2038} |
| `unrecognizedNodeProcesses` | {'int': 2038} |
| `unrecognizedNodePssKb` | {'int': 2038} |
| `unrecognizedOtherPssKb` | {'int': 2038} |
| `webBotAuthPssKb` | {'int': 2038} |
| `websockifyPssKb` | {'int': 2038} |
| `windowRouterPssKb` | {'int': 2038} |
| `x11vncPssKb` | {'int': 2038} |
| `xfcePanelPssKb` | {'int': 2038} |
| `xfwm4PssKb` | {'int': 2038} |
| `xvfbPssKb` | {'int': 2038} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 397} |
| `kind` | {'str': 397} |
| `source` | {'str': 397} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2038 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
