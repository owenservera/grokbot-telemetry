# sandbox_telemetry_parse — 2026-12-31 22:58:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5308904 lines=7574
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3425 |
| `process_role_sample` | 3425 |
| `store_fuse_start` | 712 |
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
| `chromeBrowserPssKb` | {'int': 3425} |
| `chromeGpuPssKb` | {'int': 3425} |
| `chromeOtherPssKb` | {'int': 3425} |
| `chromeProcesses` | {'int': 3425} |
| `chromeProfiles` | {'int': 3425} |
| `chromeRendererMaxPssKb` | {'int': 3425} |
| `chromeRendererPssKb` | {'int': 3425} |
| `chromeRenderers` | {'int': 3425} |
| `chromeTabs` | {'int': 3425} |
| `chromeTabsProbedProfiles` | {'int': 3425} |
| `chromeUtilityPssKb` | {'int': 3425} |
| `desktopPssKb` | {'int': 3425} |
| `hostPssKb` | {'int': 3425} |
| `initMode` | {'str': 3425} |
| `kind` | {'str': 3425} |
| `memAvailableKb` | {'int': 3425} |
| `memTotalKb` | {'int': 3425} |
| `memoryTuning` | {'bool': 3425} |
| `otherPssKb` | {'int': 3425} |
| `processes` | {'int': 3425} |
| `pssFallbackProcesses` | {'int': 3425} |
| `pssShmemKb` | {'int': 3425} |
| `shmemKb` | {'int': 3425} |
| `systemdProcesses` | {'int': 3425} |
| `systemdPssKb` | {'int': 3425} |
| `tmpfsDevShmKb` | {'int': 3425} |
| `tmpfsOtherKb` | {'int': 3425} |
| `tmpfsRunKb` | {'int': 3425} |
| `tmpfsRunUserKb` | {'int': 3425} |
| `tmpfsTailnetKb` | {'int': 3425} |
| `tmpfsTotalUsedKb` | {'int': 3425} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3425} |
| `boundedLogPssKb` | {'int': 3425} |
| `boxNodeOtherPssKb` | {'int': 3425} |
| `boxSystemPssKb` | {'int': 3425} |
| `cookiePersistPssKb` | {'int': 3425} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3425} |
| `desktopOtherPssKb` | {'int': 3425} |
| `egressTunnelPssKb` | {'int': 3425} |
| `execDaemonPrimaryPssKb` | {'int': 3425} |
| `execDaemonWindowProcesses` | {'int': 3425} |
| `execDaemonWindowPssKb` | {'int': 3425} |
| `exitWatchPssKb` | {'int': 3425} |
| `kind` | {'str': 3425} |
| `memoryTuning` | {'bool': 3425} |
| `memoryWatchPssKb` | {'int': 3425} |
| `picomPssKb` | {'int': 3425} |
| `playwrightServerPssKb` | {'int': 3425} |
| `playwrightWorkerPssKb` | {'int': 3425} |
| `sandHostPssKb` | {'int': 3425} |
| `sessionSyncPssKb` | {'int': 3425} |
| `storeFusePssKb` | {'int': 3425} |
| `supervisorPssKb` | {'int': 3425} |
| `systemdJournaldPssKb` | {'int': 3425} |
| `systemdOtherPssKb` | {'int': 3425} |
| `trustAnchorsPssKb` | {'int': 3425} |
| `uaGovernorPssKb` | {'int': 3425} |
| `unrecognizedNodeProcesses` | {'int': 3425} |
| `unrecognizedNodePssKb` | {'int': 3425} |
| `unrecognizedOtherPssKb` | {'int': 3425} |
| `webBotAuthPssKb` | {'int': 3425} |
| `websockifyPssKb` | {'int': 3425} |
| `windowRouterPssKb` | {'int': 3425} |
| `x11vncPssKb` | {'int': 3425} |
| `xfcePanelPssKb` | {'int': 3425} |
| `xfwm4PssKb` | {'int': 3425} |
| `xvfbPssKb` | {'int': 3425} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 712} |
| `kind` | {'str': 712} |
| `source` | {'str': 712} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3425 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
