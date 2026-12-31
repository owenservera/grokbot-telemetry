# sandbox_telemetry_parse — 2026-12-31 14:32:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4788504 lines=6817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3090 |
| `process_role_sample` | 3090 |
| `store_fuse_start` | 625 |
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
| `chromeBrowserPssKb` | {'int': 3090} |
| `chromeGpuPssKb` | {'int': 3090} |
| `chromeOtherPssKb` | {'int': 3090} |
| `chromeProcesses` | {'int': 3090} |
| `chromeProfiles` | {'int': 3090} |
| `chromeRendererMaxPssKb` | {'int': 3090} |
| `chromeRendererPssKb` | {'int': 3090} |
| `chromeRenderers` | {'int': 3090} |
| `chromeTabs` | {'int': 3090} |
| `chromeTabsProbedProfiles` | {'int': 3090} |
| `chromeUtilityPssKb` | {'int': 3090} |
| `desktopPssKb` | {'int': 3090} |
| `hostPssKb` | {'int': 3090} |
| `initMode` | {'str': 3090} |
| `kind` | {'str': 3090} |
| `memAvailableKb` | {'int': 3090} |
| `memTotalKb` | {'int': 3090} |
| `memoryTuning` | {'bool': 3090} |
| `otherPssKb` | {'int': 3090} |
| `processes` | {'int': 3090} |
| `pssFallbackProcesses` | {'int': 3090} |
| `pssShmemKb` | {'int': 3090} |
| `shmemKb` | {'int': 3090} |
| `systemdProcesses` | {'int': 3090} |
| `systemdPssKb` | {'int': 3090} |
| `tmpfsDevShmKb` | {'int': 3090} |
| `tmpfsOtherKb` | {'int': 3090} |
| `tmpfsRunKb` | {'int': 3090} |
| `tmpfsRunUserKb` | {'int': 3090} |
| `tmpfsTailnetKb` | {'int': 3090} |
| `tmpfsTotalUsedKb` | {'int': 3090} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3090} |
| `boundedLogPssKb` | {'int': 3090} |
| `boxNodeOtherPssKb` | {'int': 3090} |
| `boxSystemPssKb` | {'int': 3090} |
| `cookiePersistPssKb` | {'int': 3090} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3090} |
| `desktopOtherPssKb` | {'int': 3090} |
| `egressTunnelPssKb` | {'int': 3090} |
| `execDaemonPrimaryPssKb` | {'int': 3090} |
| `execDaemonWindowProcesses` | {'int': 3090} |
| `execDaemonWindowPssKb` | {'int': 3090} |
| `exitWatchPssKb` | {'int': 3090} |
| `kind` | {'str': 3090} |
| `memoryTuning` | {'bool': 3090} |
| `memoryWatchPssKb` | {'int': 3090} |
| `picomPssKb` | {'int': 3090} |
| `playwrightServerPssKb` | {'int': 3090} |
| `playwrightWorkerPssKb` | {'int': 3090} |
| `sandHostPssKb` | {'int': 3090} |
| `sessionSyncPssKb` | {'int': 3090} |
| `storeFusePssKb` | {'int': 3090} |
| `supervisorPssKb` | {'int': 3090} |
| `systemdJournaldPssKb` | {'int': 3090} |
| `systemdOtherPssKb` | {'int': 3090} |
| `trustAnchorsPssKb` | {'int': 3090} |
| `uaGovernorPssKb` | {'int': 3090} |
| `unrecognizedNodeProcesses` | {'int': 3090} |
| `unrecognizedNodePssKb` | {'int': 3090} |
| `unrecognizedOtherPssKb` | {'int': 3090} |
| `webBotAuthPssKb` | {'int': 3090} |
| `websockifyPssKb` | {'int': 3090} |
| `windowRouterPssKb` | {'int': 3090} |
| `x11vncPssKb` | {'int': 3090} |
| `xfcePanelPssKb` | {'int': 3090} |
| `xfwm4PssKb` | {'int': 3090} |
| `xvfbPssKb` | {'int': 3090} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 625} |
| `kind` | {'str': 625} |
| `source` | {'str': 625} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3090 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
