# sandbox_telemetry_parse — 2026-12-28 14:38:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=26828 lines=43
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 17 |
| `process_role_sample` | 17 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |
| `store_fuse_start` | 1 |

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
| `chromeBrowserPssKb` | {'int': 17} |
| `chromeGpuPssKb` | {'int': 17} |
| `chromeOtherPssKb` | {'int': 17} |
| `chromeProcesses` | {'int': 17} |
| `chromeProfiles` | {'int': 17} |
| `chromeRendererMaxPssKb` | {'int': 17} |
| `chromeRendererPssKb` | {'int': 17} |
| `chromeRenderers` | {'int': 17} |
| `chromeTabs` | {'int': 17} |
| `chromeTabsProbedProfiles` | {'int': 17} |
| `chromeUtilityPssKb` | {'int': 17} |
| `desktopPssKb` | {'int': 17} |
| `hostPssKb` | {'int': 17} |
| `initMode` | {'str': 17} |
| `kind` | {'str': 17} |
| `memAvailableKb` | {'int': 17} |
| `memTotalKb` | {'int': 17} |
| `memoryTuning` | {'bool': 17} |
| `otherPssKb` | {'int': 17} |
| `processes` | {'int': 17} |
| `pssFallbackProcesses` | {'int': 17} |
| `pssShmemKb` | {'int': 17} |
| `shmemKb` | {'int': 17} |
| `systemdProcesses` | {'int': 17} |
| `systemdPssKb` | {'int': 17} |
| `tmpfsDevShmKb` | {'int': 17} |
| `tmpfsOtherKb` | {'int': 17} |
| `tmpfsRunKb` | {'int': 17} |
| `tmpfsRunUserKb` | {'int': 17} |
| `tmpfsTailnetKb` | {'int': 17} |
| `tmpfsTotalUsedKb` | {'int': 17} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 17} |
| `boundedLogPssKb` | {'int': 17} |
| `boxNodeOtherPssKb` | {'int': 17} |
| `boxSystemPssKb` | {'int': 17} |
| `cookiePersistPssKb` | {'int': 17} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 17} |
| `desktopOtherPssKb` | {'int': 17} |
| `egressTunnelPssKb` | {'int': 17} |
| `execDaemonPrimaryPssKb` | {'int': 17} |
| `execDaemonWindowProcesses` | {'int': 17} |
| `execDaemonWindowPssKb` | {'int': 17} |
| `exitWatchPssKb` | {'int': 17} |
| `kind` | {'str': 17} |
| `memoryTuning` | {'bool': 17} |
| `memoryWatchPssKb` | {'int': 17} |
| `picomPssKb` | {'int': 17} |
| `playwrightServerPssKb` | {'int': 17} |
| `playwrightWorkerPssKb` | {'int': 17} |
| `sandHostPssKb` | {'int': 17} |
| `sessionSyncPssKb` | {'int': 17} |
| `storeFusePssKb` | {'int': 17} |
| `supervisorPssKb` | {'int': 17} |
| `systemdJournaldPssKb` | {'int': 17} |
| `systemdOtherPssKb` | {'int': 17} |
| `trustAnchorsPssKb` | {'int': 17} |
| `uaGovernorPssKb` | {'int': 17} |
| `unrecognizedNodeProcesses` | {'int': 17} |
| `unrecognizedNodePssKb` | {'int': 17} |
| `unrecognizedOtherPssKb` | {'int': 17} |
| `webBotAuthPssKb` | {'int': 17} |
| `websockifyPssKb` | {'int': 17} |
| `windowRouterPssKb` | {'int': 17} |
| `x11vncPssKb` | {'int': 17} |
| `xfcePanelPssKb` | {'int': 17} |
| `xfwm4PssKb` | {'int': 17} |
| `xvfbPssKb` | {'int': 17} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=17 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
