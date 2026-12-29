# sandbox_telemetry_parse — 2026-12-29 10:42:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1376394 lines=1961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 888 |
| `process_role_sample` | 888 |
| `store_fuse_start` | 177 |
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
| `chromeBrowserPssKb` | {'int': 888} |
| `chromeGpuPssKb` | {'int': 888} |
| `chromeOtherPssKb` | {'int': 888} |
| `chromeProcesses` | {'int': 888} |
| `chromeProfiles` | {'int': 888} |
| `chromeRendererMaxPssKb` | {'int': 888} |
| `chromeRendererPssKb` | {'int': 888} |
| `chromeRenderers` | {'int': 888} |
| `chromeTabs` | {'int': 888} |
| `chromeTabsProbedProfiles` | {'int': 888} |
| `chromeUtilityPssKb` | {'int': 888} |
| `desktopPssKb` | {'int': 888} |
| `hostPssKb` | {'int': 888} |
| `initMode` | {'str': 888} |
| `kind` | {'str': 888} |
| `memAvailableKb` | {'int': 888} |
| `memTotalKb` | {'int': 888} |
| `memoryTuning` | {'bool': 888} |
| `otherPssKb` | {'int': 888} |
| `processes` | {'int': 888} |
| `pssFallbackProcesses` | {'int': 888} |
| `pssShmemKb` | {'int': 888} |
| `shmemKb` | {'int': 888} |
| `systemdProcesses` | {'int': 888} |
| `systemdPssKb` | {'int': 888} |
| `tmpfsDevShmKb` | {'int': 888} |
| `tmpfsOtherKb` | {'int': 888} |
| `tmpfsRunKb` | {'int': 888} |
| `tmpfsRunUserKb` | {'int': 888} |
| `tmpfsTailnetKb` | {'int': 888} |
| `tmpfsTotalUsedKb` | {'int': 888} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 888} |
| `boundedLogPssKb` | {'int': 888} |
| `boxNodeOtherPssKb` | {'int': 888} |
| `boxSystemPssKb` | {'int': 888} |
| `cookiePersistPssKb` | {'int': 888} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 888} |
| `desktopOtherPssKb` | {'int': 888} |
| `egressTunnelPssKb` | {'int': 888} |
| `execDaemonPrimaryPssKb` | {'int': 888} |
| `execDaemonWindowProcesses` | {'int': 888} |
| `execDaemonWindowPssKb` | {'int': 888} |
| `exitWatchPssKb` | {'int': 888} |
| `kind` | {'str': 888} |
| `memoryTuning` | {'bool': 888} |
| `memoryWatchPssKb` | {'int': 888} |
| `picomPssKb` | {'int': 888} |
| `playwrightServerPssKb` | {'int': 888} |
| `playwrightWorkerPssKb` | {'int': 888} |
| `sandHostPssKb` | {'int': 888} |
| `sessionSyncPssKb` | {'int': 888} |
| `storeFusePssKb` | {'int': 888} |
| `supervisorPssKb` | {'int': 888} |
| `systemdJournaldPssKb` | {'int': 888} |
| `systemdOtherPssKb` | {'int': 888} |
| `trustAnchorsPssKb` | {'int': 888} |
| `uaGovernorPssKb` | {'int': 888} |
| `unrecognizedNodeProcesses` | {'int': 888} |
| `unrecognizedNodePssKb` | {'int': 888} |
| `unrecognizedOtherPssKb` | {'int': 888} |
| `webBotAuthPssKb` | {'int': 888} |
| `websockifyPssKb` | {'int': 888} |
| `windowRouterPssKb` | {'int': 888} |
| `x11vncPssKb` | {'int': 888} |
| `xfcePanelPssKb` | {'int': 888} |
| `xfwm4PssKb` | {'int': 888} |
| `xvfbPssKb` | {'int': 888} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 177} |
| `kind` | {'str': 177} |
| `source` | {'str': 177} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=888 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
