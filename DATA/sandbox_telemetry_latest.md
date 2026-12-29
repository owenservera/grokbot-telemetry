# sandbox_telemetry_parse — 2026-12-29 20:21:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2017359 lines=2869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1302 |
| `process_role_sample` | 1302 |
| `store_fuse_start` | 257 |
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
| `chromeBrowserPssKb` | {'int': 1302} |
| `chromeGpuPssKb` | {'int': 1302} |
| `chromeOtherPssKb` | {'int': 1302} |
| `chromeProcesses` | {'int': 1302} |
| `chromeProfiles` | {'int': 1302} |
| `chromeRendererMaxPssKb` | {'int': 1302} |
| `chromeRendererPssKb` | {'int': 1302} |
| `chromeRenderers` | {'int': 1302} |
| `chromeTabs` | {'int': 1302} |
| `chromeTabsProbedProfiles` | {'int': 1302} |
| `chromeUtilityPssKb` | {'int': 1302} |
| `desktopPssKb` | {'int': 1302} |
| `hostPssKb` | {'int': 1302} |
| `initMode` | {'str': 1302} |
| `kind` | {'str': 1302} |
| `memAvailableKb` | {'int': 1302} |
| `memTotalKb` | {'int': 1302} |
| `memoryTuning` | {'bool': 1302} |
| `otherPssKb` | {'int': 1302} |
| `processes` | {'int': 1302} |
| `pssFallbackProcesses` | {'int': 1302} |
| `pssShmemKb` | {'int': 1302} |
| `shmemKb` | {'int': 1302} |
| `systemdProcesses` | {'int': 1302} |
| `systemdPssKb` | {'int': 1302} |
| `tmpfsDevShmKb` | {'int': 1302} |
| `tmpfsOtherKb` | {'int': 1302} |
| `tmpfsRunKb` | {'int': 1302} |
| `tmpfsRunUserKb` | {'int': 1302} |
| `tmpfsTailnetKb` | {'int': 1302} |
| `tmpfsTotalUsedKb` | {'int': 1302} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1302} |
| `boundedLogPssKb` | {'int': 1302} |
| `boxNodeOtherPssKb` | {'int': 1302} |
| `boxSystemPssKb` | {'int': 1302} |
| `cookiePersistPssKb` | {'int': 1302} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1302} |
| `desktopOtherPssKb` | {'int': 1302} |
| `egressTunnelPssKb` | {'int': 1302} |
| `execDaemonPrimaryPssKb` | {'int': 1302} |
| `execDaemonWindowProcesses` | {'int': 1302} |
| `execDaemonWindowPssKb` | {'int': 1302} |
| `exitWatchPssKb` | {'int': 1302} |
| `kind` | {'str': 1302} |
| `memoryTuning` | {'bool': 1302} |
| `memoryWatchPssKb` | {'int': 1302} |
| `picomPssKb` | {'int': 1302} |
| `playwrightServerPssKb` | {'int': 1302} |
| `playwrightWorkerPssKb` | {'int': 1302} |
| `sandHostPssKb` | {'int': 1302} |
| `sessionSyncPssKb` | {'int': 1302} |
| `storeFusePssKb` | {'int': 1302} |
| `supervisorPssKb` | {'int': 1302} |
| `systemdJournaldPssKb` | {'int': 1302} |
| `systemdOtherPssKb` | {'int': 1302} |
| `trustAnchorsPssKb` | {'int': 1302} |
| `uaGovernorPssKb` | {'int': 1302} |
| `unrecognizedNodeProcesses` | {'int': 1302} |
| `unrecognizedNodePssKb` | {'int': 1302} |
| `unrecognizedOtherPssKb` | {'int': 1302} |
| `webBotAuthPssKb` | {'int': 1302} |
| `websockifyPssKb` | {'int': 1302} |
| `windowRouterPssKb` | {'int': 1302} |
| `x11vncPssKb` | {'int': 1302} |
| `xfcePanelPssKb` | {'int': 1302} |
| `xfwm4PssKb` | {'int': 1302} |
| `xvfbPssKb` | {'int': 1302} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 257} |
| `kind` | {'str': 257} |
| `source` | {'str': 257} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1302 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
