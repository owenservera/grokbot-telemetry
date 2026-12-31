# sandbox_telemetry_parse — 2026-12-31 15:43:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4866017 lines=6928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3140 |
| `process_role_sample` | 3140 |
| `store_fuse_start` | 636 |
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
| `chromeBrowserPssKb` | {'int': 3140} |
| `chromeGpuPssKb` | {'int': 3140} |
| `chromeOtherPssKb` | {'int': 3140} |
| `chromeProcesses` | {'int': 3140} |
| `chromeProfiles` | {'int': 3140} |
| `chromeRendererMaxPssKb` | {'int': 3140} |
| `chromeRendererPssKb` | {'int': 3140} |
| `chromeRenderers` | {'int': 3140} |
| `chromeTabs` | {'int': 3140} |
| `chromeTabsProbedProfiles` | {'int': 3140} |
| `chromeUtilityPssKb` | {'int': 3140} |
| `desktopPssKb` | {'int': 3140} |
| `hostPssKb` | {'int': 3140} |
| `initMode` | {'str': 3140} |
| `kind` | {'str': 3140} |
| `memAvailableKb` | {'int': 3140} |
| `memTotalKb` | {'int': 3140} |
| `memoryTuning` | {'bool': 3140} |
| `otherPssKb` | {'int': 3140} |
| `processes` | {'int': 3140} |
| `pssFallbackProcesses` | {'int': 3140} |
| `pssShmemKb` | {'int': 3140} |
| `shmemKb` | {'int': 3140} |
| `systemdProcesses` | {'int': 3140} |
| `systemdPssKb` | {'int': 3140} |
| `tmpfsDevShmKb` | {'int': 3140} |
| `tmpfsOtherKb` | {'int': 3140} |
| `tmpfsRunKb` | {'int': 3140} |
| `tmpfsRunUserKb` | {'int': 3140} |
| `tmpfsTailnetKb` | {'int': 3140} |
| `tmpfsTotalUsedKb` | {'int': 3140} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3140} |
| `boundedLogPssKb` | {'int': 3140} |
| `boxNodeOtherPssKb` | {'int': 3140} |
| `boxSystemPssKb` | {'int': 3140} |
| `cookiePersistPssKb` | {'int': 3140} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3140} |
| `desktopOtherPssKb` | {'int': 3140} |
| `egressTunnelPssKb` | {'int': 3140} |
| `execDaemonPrimaryPssKb` | {'int': 3140} |
| `execDaemonWindowProcesses` | {'int': 3140} |
| `execDaemonWindowPssKb` | {'int': 3140} |
| `exitWatchPssKb` | {'int': 3140} |
| `kind` | {'str': 3140} |
| `memoryTuning` | {'bool': 3140} |
| `memoryWatchPssKb` | {'int': 3140} |
| `picomPssKb` | {'int': 3140} |
| `playwrightServerPssKb` | {'int': 3140} |
| `playwrightWorkerPssKb` | {'int': 3140} |
| `sandHostPssKb` | {'int': 3140} |
| `sessionSyncPssKb` | {'int': 3140} |
| `storeFusePssKb` | {'int': 3140} |
| `supervisorPssKb` | {'int': 3140} |
| `systemdJournaldPssKb` | {'int': 3140} |
| `systemdOtherPssKb` | {'int': 3140} |
| `trustAnchorsPssKb` | {'int': 3140} |
| `uaGovernorPssKb` | {'int': 3140} |
| `unrecognizedNodeProcesses` | {'int': 3140} |
| `unrecognizedNodePssKb` | {'int': 3140} |
| `unrecognizedOtherPssKb` | {'int': 3140} |
| `webBotAuthPssKb` | {'int': 3140} |
| `websockifyPssKb` | {'int': 3140} |
| `windowRouterPssKb` | {'int': 3140} |
| `x11vncPssKb` | {'int': 3140} |
| `xfcePanelPssKb` | {'int': 3140} |
| `xfwm4PssKb` | {'int': 3140} |
| `xvfbPssKb` | {'int': 3140} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 636} |
| `kind` | {'str': 636} |
| `source` | {'str': 636} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3140 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
