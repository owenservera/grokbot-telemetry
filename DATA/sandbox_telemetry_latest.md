# sandbox_telemetry_parse — 2026-12-31 13:40:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4731098 lines=6734
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3053 |
| `process_role_sample` | 3053 |
| `store_fuse_start` | 616 |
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
| `chromeBrowserPssKb` | {'int': 3053} |
| `chromeGpuPssKb` | {'int': 3053} |
| `chromeOtherPssKb` | {'int': 3053} |
| `chromeProcesses` | {'int': 3053} |
| `chromeProfiles` | {'int': 3053} |
| `chromeRendererMaxPssKb` | {'int': 3053} |
| `chromeRendererPssKb` | {'int': 3053} |
| `chromeRenderers` | {'int': 3053} |
| `chromeTabs` | {'int': 3053} |
| `chromeTabsProbedProfiles` | {'int': 3053} |
| `chromeUtilityPssKb` | {'int': 3053} |
| `desktopPssKb` | {'int': 3053} |
| `hostPssKb` | {'int': 3053} |
| `initMode` | {'str': 3053} |
| `kind` | {'str': 3053} |
| `memAvailableKb` | {'int': 3053} |
| `memTotalKb` | {'int': 3053} |
| `memoryTuning` | {'bool': 3053} |
| `otherPssKb` | {'int': 3053} |
| `processes` | {'int': 3053} |
| `pssFallbackProcesses` | {'int': 3053} |
| `pssShmemKb` | {'int': 3053} |
| `shmemKb` | {'int': 3053} |
| `systemdProcesses` | {'int': 3053} |
| `systemdPssKb` | {'int': 3053} |
| `tmpfsDevShmKb` | {'int': 3053} |
| `tmpfsOtherKb` | {'int': 3053} |
| `tmpfsRunKb` | {'int': 3053} |
| `tmpfsRunUserKb` | {'int': 3053} |
| `tmpfsTailnetKb` | {'int': 3053} |
| `tmpfsTotalUsedKb` | {'int': 3053} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3053} |
| `boundedLogPssKb` | {'int': 3053} |
| `boxNodeOtherPssKb` | {'int': 3053} |
| `boxSystemPssKb` | {'int': 3053} |
| `cookiePersistPssKb` | {'int': 3053} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3053} |
| `desktopOtherPssKb` | {'int': 3053} |
| `egressTunnelPssKb` | {'int': 3053} |
| `execDaemonPrimaryPssKb` | {'int': 3053} |
| `execDaemonWindowProcesses` | {'int': 3053} |
| `execDaemonWindowPssKb` | {'int': 3053} |
| `exitWatchPssKb` | {'int': 3053} |
| `kind` | {'str': 3053} |
| `memoryTuning` | {'bool': 3053} |
| `memoryWatchPssKb` | {'int': 3053} |
| `picomPssKb` | {'int': 3053} |
| `playwrightServerPssKb` | {'int': 3053} |
| `playwrightWorkerPssKb` | {'int': 3053} |
| `sandHostPssKb` | {'int': 3053} |
| `sessionSyncPssKb` | {'int': 3053} |
| `storeFusePssKb` | {'int': 3053} |
| `supervisorPssKb` | {'int': 3053} |
| `systemdJournaldPssKb` | {'int': 3053} |
| `systemdOtherPssKb` | {'int': 3053} |
| `trustAnchorsPssKb` | {'int': 3053} |
| `uaGovernorPssKb` | {'int': 3053} |
| `unrecognizedNodeProcesses` | {'int': 3053} |
| `unrecognizedNodePssKb` | {'int': 3053} |
| `unrecognizedOtherPssKb` | {'int': 3053} |
| `webBotAuthPssKb` | {'int': 3053} |
| `websockifyPssKb` | {'int': 3053} |
| `windowRouterPssKb` | {'int': 3053} |
| `x11vncPssKb` | {'int': 3053} |
| `xfcePanelPssKb` | {'int': 3053} |
| `xfwm4PssKb` | {'int': 3053} |
| `xvfbPssKb` | {'int': 3053} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 616} |
| `kind` | {'str': 616} |
| `source` | {'str': 616} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3053 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
