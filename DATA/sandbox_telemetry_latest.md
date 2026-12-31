# sandbox_telemetry_parse — 2026-12-31 16:36:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4921908 lines=7009
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3176 |
| `process_role_sample` | 3176 |
| `store_fuse_start` | 645 |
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
| `chromeBrowserPssKb` | {'int': 3176} |
| `chromeGpuPssKb` | {'int': 3176} |
| `chromeOtherPssKb` | {'int': 3176} |
| `chromeProcesses` | {'int': 3176} |
| `chromeProfiles` | {'int': 3176} |
| `chromeRendererMaxPssKb` | {'int': 3176} |
| `chromeRendererPssKb` | {'int': 3176} |
| `chromeRenderers` | {'int': 3176} |
| `chromeTabs` | {'int': 3176} |
| `chromeTabsProbedProfiles` | {'int': 3176} |
| `chromeUtilityPssKb` | {'int': 3176} |
| `desktopPssKb` | {'int': 3176} |
| `hostPssKb` | {'int': 3176} |
| `initMode` | {'str': 3176} |
| `kind` | {'str': 3176} |
| `memAvailableKb` | {'int': 3176} |
| `memTotalKb` | {'int': 3176} |
| `memoryTuning` | {'bool': 3176} |
| `otherPssKb` | {'int': 3176} |
| `processes` | {'int': 3176} |
| `pssFallbackProcesses` | {'int': 3176} |
| `pssShmemKb` | {'int': 3176} |
| `shmemKb` | {'int': 3176} |
| `systemdProcesses` | {'int': 3176} |
| `systemdPssKb` | {'int': 3176} |
| `tmpfsDevShmKb` | {'int': 3176} |
| `tmpfsOtherKb` | {'int': 3176} |
| `tmpfsRunKb` | {'int': 3176} |
| `tmpfsRunUserKb` | {'int': 3176} |
| `tmpfsTailnetKb` | {'int': 3176} |
| `tmpfsTotalUsedKb` | {'int': 3176} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3176} |
| `boundedLogPssKb` | {'int': 3176} |
| `boxNodeOtherPssKb` | {'int': 3176} |
| `boxSystemPssKb` | {'int': 3176} |
| `cookiePersistPssKb` | {'int': 3176} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3176} |
| `desktopOtherPssKb` | {'int': 3176} |
| `egressTunnelPssKb` | {'int': 3176} |
| `execDaemonPrimaryPssKb` | {'int': 3176} |
| `execDaemonWindowProcesses` | {'int': 3176} |
| `execDaemonWindowPssKb` | {'int': 3176} |
| `exitWatchPssKb` | {'int': 3176} |
| `kind` | {'str': 3176} |
| `memoryTuning` | {'bool': 3176} |
| `memoryWatchPssKb` | {'int': 3176} |
| `picomPssKb` | {'int': 3176} |
| `playwrightServerPssKb` | {'int': 3176} |
| `playwrightWorkerPssKb` | {'int': 3176} |
| `sandHostPssKb` | {'int': 3176} |
| `sessionSyncPssKb` | {'int': 3176} |
| `storeFusePssKb` | {'int': 3176} |
| `supervisorPssKb` | {'int': 3176} |
| `systemdJournaldPssKb` | {'int': 3176} |
| `systemdOtherPssKb` | {'int': 3176} |
| `trustAnchorsPssKb` | {'int': 3176} |
| `uaGovernorPssKb` | {'int': 3176} |
| `unrecognizedNodeProcesses` | {'int': 3176} |
| `unrecognizedNodePssKb` | {'int': 3176} |
| `unrecognizedOtherPssKb` | {'int': 3176} |
| `webBotAuthPssKb` | {'int': 3176} |
| `websockifyPssKb` | {'int': 3176} |
| `windowRouterPssKb` | {'int': 3176} |
| `x11vncPssKb` | {'int': 3176} |
| `xfcePanelPssKb` | {'int': 3176} |
| `xfwm4PssKb` | {'int': 3176} |
| `xvfbPssKb` | {'int': 3176} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 645} |
| `kind` | {'str': 645} |
| `source` | {'str': 645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3176 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
