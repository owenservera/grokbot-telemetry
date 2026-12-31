# sandbox_telemetry_parse — 2026-12-31 15:06:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4819711 lines=6864
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3110 |
| `process_role_sample` | 3110 |
| `store_fuse_start` | 632 |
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
| `chromeBrowserPssKb` | {'int': 3110} |
| `chromeGpuPssKb` | {'int': 3110} |
| `chromeOtherPssKb` | {'int': 3110} |
| `chromeProcesses` | {'int': 3110} |
| `chromeProfiles` | {'int': 3110} |
| `chromeRendererMaxPssKb` | {'int': 3110} |
| `chromeRendererPssKb` | {'int': 3110} |
| `chromeRenderers` | {'int': 3110} |
| `chromeTabs` | {'int': 3110} |
| `chromeTabsProbedProfiles` | {'int': 3110} |
| `chromeUtilityPssKb` | {'int': 3110} |
| `desktopPssKb` | {'int': 3110} |
| `hostPssKb` | {'int': 3110} |
| `initMode` | {'str': 3110} |
| `kind` | {'str': 3110} |
| `memAvailableKb` | {'int': 3110} |
| `memTotalKb` | {'int': 3110} |
| `memoryTuning` | {'bool': 3110} |
| `otherPssKb` | {'int': 3110} |
| `processes` | {'int': 3110} |
| `pssFallbackProcesses` | {'int': 3110} |
| `pssShmemKb` | {'int': 3110} |
| `shmemKb` | {'int': 3110} |
| `systemdProcesses` | {'int': 3110} |
| `systemdPssKb` | {'int': 3110} |
| `tmpfsDevShmKb` | {'int': 3110} |
| `tmpfsOtherKb` | {'int': 3110} |
| `tmpfsRunKb` | {'int': 3110} |
| `tmpfsRunUserKb` | {'int': 3110} |
| `tmpfsTailnetKb` | {'int': 3110} |
| `tmpfsTotalUsedKb` | {'int': 3110} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3110} |
| `boundedLogPssKb` | {'int': 3110} |
| `boxNodeOtherPssKb` | {'int': 3110} |
| `boxSystemPssKb` | {'int': 3110} |
| `cookiePersistPssKb` | {'int': 3110} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3110} |
| `desktopOtherPssKb` | {'int': 3110} |
| `egressTunnelPssKb` | {'int': 3110} |
| `execDaemonPrimaryPssKb` | {'int': 3110} |
| `execDaemonWindowProcesses` | {'int': 3110} |
| `execDaemonWindowPssKb` | {'int': 3110} |
| `exitWatchPssKb` | {'int': 3110} |
| `kind` | {'str': 3110} |
| `memoryTuning` | {'bool': 3110} |
| `memoryWatchPssKb` | {'int': 3110} |
| `picomPssKb` | {'int': 3110} |
| `playwrightServerPssKb` | {'int': 3110} |
| `playwrightWorkerPssKb` | {'int': 3110} |
| `sandHostPssKb` | {'int': 3110} |
| `sessionSyncPssKb` | {'int': 3110} |
| `storeFusePssKb` | {'int': 3110} |
| `supervisorPssKb` | {'int': 3110} |
| `systemdJournaldPssKb` | {'int': 3110} |
| `systemdOtherPssKb` | {'int': 3110} |
| `trustAnchorsPssKb` | {'int': 3110} |
| `uaGovernorPssKb` | {'int': 3110} |
| `unrecognizedNodeProcesses` | {'int': 3110} |
| `unrecognizedNodePssKb` | {'int': 3110} |
| `unrecognizedOtherPssKb` | {'int': 3110} |
| `webBotAuthPssKb` | {'int': 3110} |
| `websockifyPssKb` | {'int': 3110} |
| `windowRouterPssKb` | {'int': 3110} |
| `x11vncPssKb` | {'int': 3110} |
| `xfcePanelPssKb` | {'int': 3110} |
| `xfwm4PssKb` | {'int': 3110} |
| `xvfbPssKb` | {'int': 3110} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 632} |
| `kind` | {'str': 632} |
| `source` | {'str': 632} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3110 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
