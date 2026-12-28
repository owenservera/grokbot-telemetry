# sandbox_telemetry_parse — 2026-12-28 22:24:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=541667 lines=781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 349 |
| `process_role_sample` | 349 |
| `store_fuse_start` | 75 |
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
| `chromeBrowserPssKb` | {'int': 349} |
| `chromeGpuPssKb` | {'int': 349} |
| `chromeOtherPssKb` | {'int': 349} |
| `chromeProcesses` | {'int': 349} |
| `chromeProfiles` | {'int': 349} |
| `chromeRendererMaxPssKb` | {'int': 349} |
| `chromeRendererPssKb` | {'int': 349} |
| `chromeRenderers` | {'int': 349} |
| `chromeTabs` | {'int': 349} |
| `chromeTabsProbedProfiles` | {'int': 349} |
| `chromeUtilityPssKb` | {'int': 349} |
| `desktopPssKb` | {'int': 349} |
| `hostPssKb` | {'int': 349} |
| `initMode` | {'str': 349} |
| `kind` | {'str': 349} |
| `memAvailableKb` | {'int': 349} |
| `memTotalKb` | {'int': 349} |
| `memoryTuning` | {'bool': 349} |
| `otherPssKb` | {'int': 349} |
| `processes` | {'int': 349} |
| `pssFallbackProcesses` | {'int': 349} |
| `pssShmemKb` | {'int': 349} |
| `shmemKb` | {'int': 349} |
| `systemdProcesses` | {'int': 349} |
| `systemdPssKb` | {'int': 349} |
| `tmpfsDevShmKb` | {'int': 349} |
| `tmpfsOtherKb` | {'int': 349} |
| `tmpfsRunKb` | {'int': 349} |
| `tmpfsRunUserKb` | {'int': 349} |
| `tmpfsTailnetKb` | {'int': 349} |
| `tmpfsTotalUsedKb` | {'int': 349} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 349} |
| `boundedLogPssKb` | {'int': 349} |
| `boxNodeOtherPssKb` | {'int': 349} |
| `boxSystemPssKb` | {'int': 349} |
| `cookiePersistPssKb` | {'int': 349} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 349} |
| `desktopOtherPssKb` | {'int': 349} |
| `egressTunnelPssKb` | {'int': 349} |
| `execDaemonPrimaryPssKb` | {'int': 349} |
| `execDaemonWindowProcesses` | {'int': 349} |
| `execDaemonWindowPssKb` | {'int': 349} |
| `exitWatchPssKb` | {'int': 349} |
| `kind` | {'str': 349} |
| `memoryTuning` | {'bool': 349} |
| `memoryWatchPssKb` | {'int': 349} |
| `picomPssKb` | {'int': 349} |
| `playwrightServerPssKb` | {'int': 349} |
| `playwrightWorkerPssKb` | {'int': 349} |
| `sandHostPssKb` | {'int': 349} |
| `sessionSyncPssKb` | {'int': 349} |
| `storeFusePssKb` | {'int': 349} |
| `supervisorPssKb` | {'int': 349} |
| `systemdJournaldPssKb` | {'int': 349} |
| `systemdOtherPssKb` | {'int': 349} |
| `trustAnchorsPssKb` | {'int': 349} |
| `uaGovernorPssKb` | {'int': 349} |
| `unrecognizedNodeProcesses` | {'int': 349} |
| `unrecognizedNodePssKb` | {'int': 349} |
| `unrecognizedOtherPssKb` | {'int': 349} |
| `webBotAuthPssKb` | {'int': 349} |
| `websockifyPssKb` | {'int': 349} |
| `windowRouterPssKb` | {'int': 349} |
| `x11vncPssKb` | {'int': 349} |
| `xfcePanelPssKb` | {'int': 349} |
| `xfwm4PssKb` | {'int': 349} |
| `xvfbPssKb` | {'int': 349} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 75} |
| `kind` | {'str': 75} |
| `source` | {'str': 75} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=349 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
