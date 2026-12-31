# sandbox_telemetry_parse — 2026-12-31 06:34:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4273601 lines=6079
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2758 |
| `process_role_sample` | 2758 |
| `store_fuse_start` | 551 |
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
| `chromeBrowserPssKb` | {'int': 2758} |
| `chromeGpuPssKb` | {'int': 2758} |
| `chromeOtherPssKb` | {'int': 2758} |
| `chromeProcesses` | {'int': 2758} |
| `chromeProfiles` | {'int': 2758} |
| `chromeRendererMaxPssKb` | {'int': 2758} |
| `chromeRendererPssKb` | {'int': 2758} |
| `chromeRenderers` | {'int': 2758} |
| `chromeTabs` | {'int': 2758} |
| `chromeTabsProbedProfiles` | {'int': 2758} |
| `chromeUtilityPssKb` | {'int': 2758} |
| `desktopPssKb` | {'int': 2758} |
| `hostPssKb` | {'int': 2758} |
| `initMode` | {'str': 2758} |
| `kind` | {'str': 2758} |
| `memAvailableKb` | {'int': 2758} |
| `memTotalKb` | {'int': 2758} |
| `memoryTuning` | {'bool': 2758} |
| `otherPssKb` | {'int': 2758} |
| `processes` | {'int': 2758} |
| `pssFallbackProcesses` | {'int': 2758} |
| `pssShmemKb` | {'int': 2758} |
| `shmemKb` | {'int': 2758} |
| `systemdProcesses` | {'int': 2758} |
| `systemdPssKb` | {'int': 2758} |
| `tmpfsDevShmKb` | {'int': 2758} |
| `tmpfsOtherKb` | {'int': 2758} |
| `tmpfsRunKb` | {'int': 2758} |
| `tmpfsRunUserKb` | {'int': 2758} |
| `tmpfsTailnetKb` | {'int': 2758} |
| `tmpfsTotalUsedKb` | {'int': 2758} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2758} |
| `boundedLogPssKb` | {'int': 2758} |
| `boxNodeOtherPssKb` | {'int': 2758} |
| `boxSystemPssKb` | {'int': 2758} |
| `cookiePersistPssKb` | {'int': 2758} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2758} |
| `desktopOtherPssKb` | {'int': 2758} |
| `egressTunnelPssKb` | {'int': 2758} |
| `execDaemonPrimaryPssKb` | {'int': 2758} |
| `execDaemonWindowProcesses` | {'int': 2758} |
| `execDaemonWindowPssKb` | {'int': 2758} |
| `exitWatchPssKb` | {'int': 2758} |
| `kind` | {'str': 2758} |
| `memoryTuning` | {'bool': 2758} |
| `memoryWatchPssKb` | {'int': 2758} |
| `picomPssKb` | {'int': 2758} |
| `playwrightServerPssKb` | {'int': 2758} |
| `playwrightWorkerPssKb` | {'int': 2758} |
| `sandHostPssKb` | {'int': 2758} |
| `sessionSyncPssKb` | {'int': 2758} |
| `storeFusePssKb` | {'int': 2758} |
| `supervisorPssKb` | {'int': 2758} |
| `systemdJournaldPssKb` | {'int': 2758} |
| `systemdOtherPssKb` | {'int': 2758} |
| `trustAnchorsPssKb` | {'int': 2758} |
| `uaGovernorPssKb` | {'int': 2758} |
| `unrecognizedNodeProcesses` | {'int': 2758} |
| `unrecognizedNodePssKb` | {'int': 2758} |
| `unrecognizedOtherPssKb` | {'int': 2758} |
| `webBotAuthPssKb` | {'int': 2758} |
| `websockifyPssKb` | {'int': 2758} |
| `windowRouterPssKb` | {'int': 2758} |
| `x11vncPssKb` | {'int': 2758} |
| `xfcePanelPssKb` | {'int': 2758} |
| `xfwm4PssKb` | {'int': 2758} |
| `xvfbPssKb` | {'int': 2758} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 551} |
| `kind` | {'str': 551} |
| `source` | {'str': 551} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2758 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
