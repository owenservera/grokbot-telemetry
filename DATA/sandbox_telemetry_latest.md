# sandbox_telemetry_parse — 2026-12-31 13:36:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4727954 lines=6729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3051 |
| `process_role_sample` | 3051 |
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
| `chromeBrowserPssKb` | {'int': 3051} |
| `chromeGpuPssKb` | {'int': 3051} |
| `chromeOtherPssKb` | {'int': 3051} |
| `chromeProcesses` | {'int': 3051} |
| `chromeProfiles` | {'int': 3051} |
| `chromeRendererMaxPssKb` | {'int': 3051} |
| `chromeRendererPssKb` | {'int': 3051} |
| `chromeRenderers` | {'int': 3051} |
| `chromeTabs` | {'int': 3051} |
| `chromeTabsProbedProfiles` | {'int': 3051} |
| `chromeUtilityPssKb` | {'int': 3051} |
| `desktopPssKb` | {'int': 3051} |
| `hostPssKb` | {'int': 3051} |
| `initMode` | {'str': 3051} |
| `kind` | {'str': 3051} |
| `memAvailableKb` | {'int': 3051} |
| `memTotalKb` | {'int': 3051} |
| `memoryTuning` | {'bool': 3051} |
| `otherPssKb` | {'int': 3051} |
| `processes` | {'int': 3051} |
| `pssFallbackProcesses` | {'int': 3051} |
| `pssShmemKb` | {'int': 3051} |
| `shmemKb` | {'int': 3051} |
| `systemdProcesses` | {'int': 3051} |
| `systemdPssKb` | {'int': 3051} |
| `tmpfsDevShmKb` | {'int': 3051} |
| `tmpfsOtherKb` | {'int': 3051} |
| `tmpfsRunKb` | {'int': 3051} |
| `tmpfsRunUserKb` | {'int': 3051} |
| `tmpfsTailnetKb` | {'int': 3051} |
| `tmpfsTotalUsedKb` | {'int': 3051} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3051} |
| `boundedLogPssKb` | {'int': 3051} |
| `boxNodeOtherPssKb` | {'int': 3051} |
| `boxSystemPssKb` | {'int': 3051} |
| `cookiePersistPssKb` | {'int': 3051} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3051} |
| `desktopOtherPssKb` | {'int': 3051} |
| `egressTunnelPssKb` | {'int': 3051} |
| `execDaemonPrimaryPssKb` | {'int': 3051} |
| `execDaemonWindowProcesses` | {'int': 3051} |
| `execDaemonWindowPssKb` | {'int': 3051} |
| `exitWatchPssKb` | {'int': 3051} |
| `kind` | {'str': 3051} |
| `memoryTuning` | {'bool': 3051} |
| `memoryWatchPssKb` | {'int': 3051} |
| `picomPssKb` | {'int': 3051} |
| `playwrightServerPssKb` | {'int': 3051} |
| `playwrightWorkerPssKb` | {'int': 3051} |
| `sandHostPssKb` | {'int': 3051} |
| `sessionSyncPssKb` | {'int': 3051} |
| `storeFusePssKb` | {'int': 3051} |
| `supervisorPssKb` | {'int': 3051} |
| `systemdJournaldPssKb` | {'int': 3051} |
| `systemdOtherPssKb` | {'int': 3051} |
| `trustAnchorsPssKb` | {'int': 3051} |
| `uaGovernorPssKb` | {'int': 3051} |
| `unrecognizedNodeProcesses` | {'int': 3051} |
| `unrecognizedNodePssKb` | {'int': 3051} |
| `unrecognizedOtherPssKb` | {'int': 3051} |
| `webBotAuthPssKb` | {'int': 3051} |
| `websockifyPssKb` | {'int': 3051} |
| `windowRouterPssKb` | {'int': 3051} |
| `x11vncPssKb` | {'int': 3051} |
| `xfcePanelPssKb` | {'int': 3051} |
| `xfwm4PssKb` | {'int': 3051} |
| `xvfbPssKb` | {'int': 3051} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 615} |
| `kind` | {'str': 615} |
| `source` | {'str': 615} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3051 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
