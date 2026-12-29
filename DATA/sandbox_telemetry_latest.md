# sandbox_telemetry_parse — 2026-12-29 21:26:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2090172 lines=2972
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1349 |
| `process_role_sample` | 1349 |
| `store_fuse_start` | 266 |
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
| `chromeBrowserPssKb` | {'int': 1349} |
| `chromeGpuPssKb` | {'int': 1349} |
| `chromeOtherPssKb` | {'int': 1349} |
| `chromeProcesses` | {'int': 1349} |
| `chromeProfiles` | {'int': 1349} |
| `chromeRendererMaxPssKb` | {'int': 1349} |
| `chromeRendererPssKb` | {'int': 1349} |
| `chromeRenderers` | {'int': 1349} |
| `chromeTabs` | {'int': 1349} |
| `chromeTabsProbedProfiles` | {'int': 1349} |
| `chromeUtilityPssKb` | {'int': 1349} |
| `desktopPssKb` | {'int': 1349} |
| `hostPssKb` | {'int': 1349} |
| `initMode` | {'str': 1349} |
| `kind` | {'str': 1349} |
| `memAvailableKb` | {'int': 1349} |
| `memTotalKb` | {'int': 1349} |
| `memoryTuning` | {'bool': 1349} |
| `otherPssKb` | {'int': 1349} |
| `processes` | {'int': 1349} |
| `pssFallbackProcesses` | {'int': 1349} |
| `pssShmemKb` | {'int': 1349} |
| `shmemKb` | {'int': 1349} |
| `systemdProcesses` | {'int': 1349} |
| `systemdPssKb` | {'int': 1349} |
| `tmpfsDevShmKb` | {'int': 1349} |
| `tmpfsOtherKb` | {'int': 1349} |
| `tmpfsRunKb` | {'int': 1349} |
| `tmpfsRunUserKb` | {'int': 1349} |
| `tmpfsTailnetKb` | {'int': 1349} |
| `tmpfsTotalUsedKb` | {'int': 1349} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1349} |
| `boundedLogPssKb` | {'int': 1349} |
| `boxNodeOtherPssKb` | {'int': 1349} |
| `boxSystemPssKb` | {'int': 1349} |
| `cookiePersistPssKb` | {'int': 1349} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1349} |
| `desktopOtherPssKb` | {'int': 1349} |
| `egressTunnelPssKb` | {'int': 1349} |
| `execDaemonPrimaryPssKb` | {'int': 1349} |
| `execDaemonWindowProcesses` | {'int': 1349} |
| `execDaemonWindowPssKb` | {'int': 1349} |
| `exitWatchPssKb` | {'int': 1349} |
| `kind` | {'str': 1349} |
| `memoryTuning` | {'bool': 1349} |
| `memoryWatchPssKb` | {'int': 1349} |
| `picomPssKb` | {'int': 1349} |
| `playwrightServerPssKb` | {'int': 1349} |
| `playwrightWorkerPssKb` | {'int': 1349} |
| `sandHostPssKb` | {'int': 1349} |
| `sessionSyncPssKb` | {'int': 1349} |
| `storeFusePssKb` | {'int': 1349} |
| `supervisorPssKb` | {'int': 1349} |
| `systemdJournaldPssKb` | {'int': 1349} |
| `systemdOtherPssKb` | {'int': 1349} |
| `trustAnchorsPssKb` | {'int': 1349} |
| `uaGovernorPssKb` | {'int': 1349} |
| `unrecognizedNodeProcesses` | {'int': 1349} |
| `unrecognizedNodePssKb` | {'int': 1349} |
| `unrecognizedOtherPssKb` | {'int': 1349} |
| `webBotAuthPssKb` | {'int': 1349} |
| `websockifyPssKb` | {'int': 1349} |
| `windowRouterPssKb` | {'int': 1349} |
| `x11vncPssKb` | {'int': 1349} |
| `xfcePanelPssKb` | {'int': 1349} |
| `xfwm4PssKb` | {'int': 1349} |
| `xvfbPssKb` | {'int': 1349} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1349 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
