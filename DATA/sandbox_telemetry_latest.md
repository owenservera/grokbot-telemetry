# sandbox_telemetry_parse — 2026-12-30 16:21:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3343232 lines=4748
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2158 |
| `process_role_sample` | 2158 |
| `store_fuse_start` | 424 |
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
| `chromeBrowserPssKb` | {'int': 2158} |
| `chromeGpuPssKb` | {'int': 2158} |
| `chromeOtherPssKb` | {'int': 2158} |
| `chromeProcesses` | {'int': 2158} |
| `chromeProfiles` | {'int': 2158} |
| `chromeRendererMaxPssKb` | {'int': 2158} |
| `chromeRendererPssKb` | {'int': 2158} |
| `chromeRenderers` | {'int': 2158} |
| `chromeTabs` | {'int': 2158} |
| `chromeTabsProbedProfiles` | {'int': 2158} |
| `chromeUtilityPssKb` | {'int': 2158} |
| `desktopPssKb` | {'int': 2158} |
| `hostPssKb` | {'int': 2158} |
| `initMode` | {'str': 2158} |
| `kind` | {'str': 2158} |
| `memAvailableKb` | {'int': 2158} |
| `memTotalKb` | {'int': 2158} |
| `memoryTuning` | {'bool': 2158} |
| `otherPssKb` | {'int': 2158} |
| `processes` | {'int': 2158} |
| `pssFallbackProcesses` | {'int': 2158} |
| `pssShmemKb` | {'int': 2158} |
| `shmemKb` | {'int': 2158} |
| `systemdProcesses` | {'int': 2158} |
| `systemdPssKb` | {'int': 2158} |
| `tmpfsDevShmKb` | {'int': 2158} |
| `tmpfsOtherKb` | {'int': 2158} |
| `tmpfsRunKb` | {'int': 2158} |
| `tmpfsRunUserKb` | {'int': 2158} |
| `tmpfsTailnetKb` | {'int': 2158} |
| `tmpfsTotalUsedKb` | {'int': 2158} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2158} |
| `boundedLogPssKb` | {'int': 2158} |
| `boxNodeOtherPssKb` | {'int': 2158} |
| `boxSystemPssKb` | {'int': 2158} |
| `cookiePersistPssKb` | {'int': 2158} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2158} |
| `desktopOtherPssKb` | {'int': 2158} |
| `egressTunnelPssKb` | {'int': 2158} |
| `execDaemonPrimaryPssKb` | {'int': 2158} |
| `execDaemonWindowProcesses` | {'int': 2158} |
| `execDaemonWindowPssKb` | {'int': 2158} |
| `exitWatchPssKb` | {'int': 2158} |
| `kind` | {'str': 2158} |
| `memoryTuning` | {'bool': 2158} |
| `memoryWatchPssKb` | {'int': 2158} |
| `picomPssKb` | {'int': 2158} |
| `playwrightServerPssKb` | {'int': 2158} |
| `playwrightWorkerPssKb` | {'int': 2158} |
| `sandHostPssKb` | {'int': 2158} |
| `sessionSyncPssKb` | {'int': 2158} |
| `storeFusePssKb` | {'int': 2158} |
| `supervisorPssKb` | {'int': 2158} |
| `systemdJournaldPssKb` | {'int': 2158} |
| `systemdOtherPssKb` | {'int': 2158} |
| `trustAnchorsPssKb` | {'int': 2158} |
| `uaGovernorPssKb` | {'int': 2158} |
| `unrecognizedNodeProcesses` | {'int': 2158} |
| `unrecognizedNodePssKb` | {'int': 2158} |
| `unrecognizedOtherPssKb` | {'int': 2158} |
| `webBotAuthPssKb` | {'int': 2158} |
| `websockifyPssKb` | {'int': 2158} |
| `windowRouterPssKb` | {'int': 2158} |
| `x11vncPssKb` | {'int': 2158} |
| `xfcePanelPssKb` | {'int': 2158} |
| `xfwm4PssKb` | {'int': 2158} |
| `xvfbPssKb` | {'int': 2158} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 424} |
| `kind` | {'str': 424} |
| `source` | {'str': 424} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2158 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
