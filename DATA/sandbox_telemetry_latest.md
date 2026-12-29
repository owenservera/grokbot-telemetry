# sandbox_telemetry_parse — 2026-12-29 15:10:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1649434 lines=2356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1064 |
| `process_role_sample` | 1064 |
| `store_fuse_start` | 220 |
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
| `chromeBrowserPssKb` | {'int': 1064} |
| `chromeGpuPssKb` | {'int': 1064} |
| `chromeOtherPssKb` | {'int': 1064} |
| `chromeProcesses` | {'int': 1064} |
| `chromeProfiles` | {'int': 1064} |
| `chromeRendererMaxPssKb` | {'int': 1064} |
| `chromeRendererPssKb` | {'int': 1064} |
| `chromeRenderers` | {'int': 1064} |
| `chromeTabs` | {'int': 1064} |
| `chromeTabsProbedProfiles` | {'int': 1064} |
| `chromeUtilityPssKb` | {'int': 1064} |
| `desktopPssKb` | {'int': 1064} |
| `hostPssKb` | {'int': 1064} |
| `initMode` | {'str': 1064} |
| `kind` | {'str': 1064} |
| `memAvailableKb` | {'int': 1064} |
| `memTotalKb` | {'int': 1064} |
| `memoryTuning` | {'bool': 1064} |
| `otherPssKb` | {'int': 1064} |
| `processes` | {'int': 1064} |
| `pssFallbackProcesses` | {'int': 1064} |
| `pssShmemKb` | {'int': 1064} |
| `shmemKb` | {'int': 1064} |
| `systemdProcesses` | {'int': 1064} |
| `systemdPssKb` | {'int': 1064} |
| `tmpfsDevShmKb` | {'int': 1064} |
| `tmpfsOtherKb` | {'int': 1064} |
| `tmpfsRunKb` | {'int': 1064} |
| `tmpfsRunUserKb` | {'int': 1064} |
| `tmpfsTailnetKb` | {'int': 1064} |
| `tmpfsTotalUsedKb` | {'int': 1064} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1064} |
| `boundedLogPssKb` | {'int': 1064} |
| `boxNodeOtherPssKb` | {'int': 1064} |
| `boxSystemPssKb` | {'int': 1064} |
| `cookiePersistPssKb` | {'int': 1064} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1064} |
| `desktopOtherPssKb` | {'int': 1064} |
| `egressTunnelPssKb` | {'int': 1064} |
| `execDaemonPrimaryPssKb` | {'int': 1064} |
| `execDaemonWindowProcesses` | {'int': 1064} |
| `execDaemonWindowPssKb` | {'int': 1064} |
| `exitWatchPssKb` | {'int': 1064} |
| `kind` | {'str': 1064} |
| `memoryTuning` | {'bool': 1064} |
| `memoryWatchPssKb` | {'int': 1064} |
| `picomPssKb` | {'int': 1064} |
| `playwrightServerPssKb` | {'int': 1064} |
| `playwrightWorkerPssKb` | {'int': 1064} |
| `sandHostPssKb` | {'int': 1064} |
| `sessionSyncPssKb` | {'int': 1064} |
| `storeFusePssKb` | {'int': 1064} |
| `supervisorPssKb` | {'int': 1064} |
| `systemdJournaldPssKb` | {'int': 1064} |
| `systemdOtherPssKb` | {'int': 1064} |
| `trustAnchorsPssKb` | {'int': 1064} |
| `uaGovernorPssKb` | {'int': 1064} |
| `unrecognizedNodeProcesses` | {'int': 1064} |
| `unrecognizedNodePssKb` | {'int': 1064} |
| `unrecognizedOtherPssKb` | {'int': 1064} |
| `webBotAuthPssKb` | {'int': 1064} |
| `websockifyPssKb` | {'int': 1064} |
| `windowRouterPssKb` | {'int': 1064} |
| `x11vncPssKb` | {'int': 1064} |
| `xfcePanelPssKb` | {'int': 1064} |
| `xfwm4PssKb` | {'int': 1064} |
| `xvfbPssKb` | {'int': 1064} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 220} |
| `kind` | {'str': 220} |
| `source` | {'str': 220} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1064 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
