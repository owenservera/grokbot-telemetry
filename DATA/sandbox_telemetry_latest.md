# sandbox_telemetry_parse — 2026-12-29 07:33:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1169069 lines=1669
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 754 |
| `process_role_sample` | 754 |
| `store_fuse_start` | 153 |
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
| `chromeBrowserPssKb` | {'int': 754} |
| `chromeGpuPssKb` | {'int': 754} |
| `chromeOtherPssKb` | {'int': 754} |
| `chromeProcesses` | {'int': 754} |
| `chromeProfiles` | {'int': 754} |
| `chromeRendererMaxPssKb` | {'int': 754} |
| `chromeRendererPssKb` | {'int': 754} |
| `chromeRenderers` | {'int': 754} |
| `chromeTabs` | {'int': 754} |
| `chromeTabsProbedProfiles` | {'int': 754} |
| `chromeUtilityPssKb` | {'int': 754} |
| `desktopPssKb` | {'int': 754} |
| `hostPssKb` | {'int': 754} |
| `initMode` | {'str': 754} |
| `kind` | {'str': 754} |
| `memAvailableKb` | {'int': 754} |
| `memTotalKb` | {'int': 754} |
| `memoryTuning` | {'bool': 754} |
| `otherPssKb` | {'int': 754} |
| `processes` | {'int': 754} |
| `pssFallbackProcesses` | {'int': 754} |
| `pssShmemKb` | {'int': 754} |
| `shmemKb` | {'int': 754} |
| `systemdProcesses` | {'int': 754} |
| `systemdPssKb` | {'int': 754} |
| `tmpfsDevShmKb` | {'int': 754} |
| `tmpfsOtherKb` | {'int': 754} |
| `tmpfsRunKb` | {'int': 754} |
| `tmpfsRunUserKb` | {'int': 754} |
| `tmpfsTailnetKb` | {'int': 754} |
| `tmpfsTotalUsedKb` | {'int': 754} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 754} |
| `boundedLogPssKb` | {'int': 754} |
| `boxNodeOtherPssKb` | {'int': 754} |
| `boxSystemPssKb` | {'int': 754} |
| `cookiePersistPssKb` | {'int': 754} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 754} |
| `desktopOtherPssKb` | {'int': 754} |
| `egressTunnelPssKb` | {'int': 754} |
| `execDaemonPrimaryPssKb` | {'int': 754} |
| `execDaemonWindowProcesses` | {'int': 754} |
| `execDaemonWindowPssKb` | {'int': 754} |
| `exitWatchPssKb` | {'int': 754} |
| `kind` | {'str': 754} |
| `memoryTuning` | {'bool': 754} |
| `memoryWatchPssKb` | {'int': 754} |
| `picomPssKb` | {'int': 754} |
| `playwrightServerPssKb` | {'int': 754} |
| `playwrightWorkerPssKb` | {'int': 754} |
| `sandHostPssKb` | {'int': 754} |
| `sessionSyncPssKb` | {'int': 754} |
| `storeFusePssKb` | {'int': 754} |
| `supervisorPssKb` | {'int': 754} |
| `systemdJournaldPssKb` | {'int': 754} |
| `systemdOtherPssKb` | {'int': 754} |
| `trustAnchorsPssKb` | {'int': 754} |
| `uaGovernorPssKb` | {'int': 754} |
| `unrecognizedNodeProcesses` | {'int': 754} |
| `unrecognizedNodePssKb` | {'int': 754} |
| `unrecognizedOtherPssKb` | {'int': 754} |
| `webBotAuthPssKb` | {'int': 754} |
| `websockifyPssKb` | {'int': 754} |
| `windowRouterPssKb` | {'int': 754} |
| `x11vncPssKb` | {'int': 754} |
| `xfcePanelPssKb` | {'int': 754} |
| `xfwm4PssKb` | {'int': 754} |
| `xvfbPssKb` | {'int': 754} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 153} |
| `kind` | {'str': 153} |
| `source` | {'str': 153} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=754 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
