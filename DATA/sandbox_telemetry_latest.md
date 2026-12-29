# sandbox_telemetry_parse — 2026-12-29 02:04:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=803362 lines=1148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 518 |
| `process_role_sample` | 518 |
| `store_fuse_start` | 104 |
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
| `chromeBrowserPssKb` | {'int': 518} |
| `chromeGpuPssKb` | {'int': 518} |
| `chromeOtherPssKb` | {'int': 518} |
| `chromeProcesses` | {'int': 518} |
| `chromeProfiles` | {'int': 518} |
| `chromeRendererMaxPssKb` | {'int': 518} |
| `chromeRendererPssKb` | {'int': 518} |
| `chromeRenderers` | {'int': 518} |
| `chromeTabs` | {'int': 518} |
| `chromeTabsProbedProfiles` | {'int': 518} |
| `chromeUtilityPssKb` | {'int': 518} |
| `desktopPssKb` | {'int': 518} |
| `hostPssKb` | {'int': 518} |
| `initMode` | {'str': 518} |
| `kind` | {'str': 518} |
| `memAvailableKb` | {'int': 518} |
| `memTotalKb` | {'int': 518} |
| `memoryTuning` | {'bool': 518} |
| `otherPssKb` | {'int': 518} |
| `processes` | {'int': 518} |
| `pssFallbackProcesses` | {'int': 518} |
| `pssShmemKb` | {'int': 518} |
| `shmemKb` | {'int': 518} |
| `systemdProcesses` | {'int': 518} |
| `systemdPssKb` | {'int': 518} |
| `tmpfsDevShmKb` | {'int': 518} |
| `tmpfsOtherKb` | {'int': 518} |
| `tmpfsRunKb` | {'int': 518} |
| `tmpfsRunUserKb` | {'int': 518} |
| `tmpfsTailnetKb` | {'int': 518} |
| `tmpfsTotalUsedKb` | {'int': 518} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 518} |
| `boundedLogPssKb` | {'int': 518} |
| `boxNodeOtherPssKb` | {'int': 518} |
| `boxSystemPssKb` | {'int': 518} |
| `cookiePersistPssKb` | {'int': 518} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 518} |
| `desktopOtherPssKb` | {'int': 518} |
| `egressTunnelPssKb` | {'int': 518} |
| `execDaemonPrimaryPssKb` | {'int': 518} |
| `execDaemonWindowProcesses` | {'int': 518} |
| `execDaemonWindowPssKb` | {'int': 518} |
| `exitWatchPssKb` | {'int': 518} |
| `kind` | {'str': 518} |
| `memoryTuning` | {'bool': 518} |
| `memoryWatchPssKb` | {'int': 518} |
| `picomPssKb` | {'int': 518} |
| `playwrightServerPssKb` | {'int': 518} |
| `playwrightWorkerPssKb` | {'int': 518} |
| `sandHostPssKb` | {'int': 518} |
| `sessionSyncPssKb` | {'int': 518} |
| `storeFusePssKb` | {'int': 518} |
| `supervisorPssKb` | {'int': 518} |
| `systemdJournaldPssKb` | {'int': 518} |
| `systemdOtherPssKb` | {'int': 518} |
| `trustAnchorsPssKb` | {'int': 518} |
| `uaGovernorPssKb` | {'int': 518} |
| `unrecognizedNodeProcesses` | {'int': 518} |
| `unrecognizedNodePssKb` | {'int': 518} |
| `unrecognizedOtherPssKb` | {'int': 518} |
| `webBotAuthPssKb` | {'int': 518} |
| `websockifyPssKb` | {'int': 518} |
| `windowRouterPssKb` | {'int': 518} |
| `x11vncPssKb` | {'int': 518} |
| `xfcePanelPssKb` | {'int': 518} |
| `xfwm4PssKb` | {'int': 518} |
| `xvfbPssKb` | {'int': 518} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 104} |
| `kind` | {'str': 104} |
| `source` | {'str': 104} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=518 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
