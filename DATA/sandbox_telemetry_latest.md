# sandbox_telemetry_parse — 2026-12-31 10:35:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4523284 lines=6437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2919 |
| `process_role_sample` | 2919 |
| `store_fuse_start` | 587 |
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
| `chromeBrowserPssKb` | {'int': 2919} |
| `chromeGpuPssKb` | {'int': 2919} |
| `chromeOtherPssKb` | {'int': 2919} |
| `chromeProcesses` | {'int': 2919} |
| `chromeProfiles` | {'int': 2919} |
| `chromeRendererMaxPssKb` | {'int': 2919} |
| `chromeRendererPssKb` | {'int': 2919} |
| `chromeRenderers` | {'int': 2919} |
| `chromeTabs` | {'int': 2919} |
| `chromeTabsProbedProfiles` | {'int': 2919} |
| `chromeUtilityPssKb` | {'int': 2919} |
| `desktopPssKb` | {'int': 2919} |
| `hostPssKb` | {'int': 2919} |
| `initMode` | {'str': 2919} |
| `kind` | {'str': 2919} |
| `memAvailableKb` | {'int': 2919} |
| `memTotalKb` | {'int': 2919} |
| `memoryTuning` | {'bool': 2919} |
| `otherPssKb` | {'int': 2919} |
| `processes` | {'int': 2919} |
| `pssFallbackProcesses` | {'int': 2919} |
| `pssShmemKb` | {'int': 2919} |
| `shmemKb` | {'int': 2919} |
| `systemdProcesses` | {'int': 2919} |
| `systemdPssKb` | {'int': 2919} |
| `tmpfsDevShmKb` | {'int': 2919} |
| `tmpfsOtherKb` | {'int': 2919} |
| `tmpfsRunKb` | {'int': 2919} |
| `tmpfsRunUserKb` | {'int': 2919} |
| `tmpfsTailnetKb` | {'int': 2919} |
| `tmpfsTotalUsedKb` | {'int': 2919} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2919} |
| `boundedLogPssKb` | {'int': 2919} |
| `boxNodeOtherPssKb` | {'int': 2919} |
| `boxSystemPssKb` | {'int': 2919} |
| `cookiePersistPssKb` | {'int': 2919} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2919} |
| `desktopOtherPssKb` | {'int': 2919} |
| `egressTunnelPssKb` | {'int': 2919} |
| `execDaemonPrimaryPssKb` | {'int': 2919} |
| `execDaemonWindowProcesses` | {'int': 2919} |
| `execDaemonWindowPssKb` | {'int': 2919} |
| `exitWatchPssKb` | {'int': 2919} |
| `kind` | {'str': 2919} |
| `memoryTuning` | {'bool': 2919} |
| `memoryWatchPssKb` | {'int': 2919} |
| `picomPssKb` | {'int': 2919} |
| `playwrightServerPssKb` | {'int': 2919} |
| `playwrightWorkerPssKb` | {'int': 2919} |
| `sandHostPssKb` | {'int': 2919} |
| `sessionSyncPssKb` | {'int': 2919} |
| `storeFusePssKb` | {'int': 2919} |
| `supervisorPssKb` | {'int': 2919} |
| `systemdJournaldPssKb` | {'int': 2919} |
| `systemdOtherPssKb` | {'int': 2919} |
| `trustAnchorsPssKb` | {'int': 2919} |
| `uaGovernorPssKb` | {'int': 2919} |
| `unrecognizedNodeProcesses` | {'int': 2919} |
| `unrecognizedNodePssKb` | {'int': 2919} |
| `unrecognizedOtherPssKb` | {'int': 2919} |
| `webBotAuthPssKb` | {'int': 2919} |
| `websockifyPssKb` | {'int': 2919} |
| `windowRouterPssKb` | {'int': 2919} |
| `x11vncPssKb` | {'int': 2919} |
| `xfcePanelPssKb` | {'int': 2919} |
| `xfwm4PssKb` | {'int': 2919} |
| `xvfbPssKb` | {'int': 2919} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2919 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
