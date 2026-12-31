# sandbox_telemetry_parse — 2026-12-31 16:08:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4890920 lines=6965
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3156 |
| `process_role_sample` | 3156 |
| `store_fuse_start` | 641 |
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
| `chromeBrowserPssKb` | {'int': 3156} |
| `chromeGpuPssKb` | {'int': 3156} |
| `chromeOtherPssKb` | {'int': 3156} |
| `chromeProcesses` | {'int': 3156} |
| `chromeProfiles` | {'int': 3156} |
| `chromeRendererMaxPssKb` | {'int': 3156} |
| `chromeRendererPssKb` | {'int': 3156} |
| `chromeRenderers` | {'int': 3156} |
| `chromeTabs` | {'int': 3156} |
| `chromeTabsProbedProfiles` | {'int': 3156} |
| `chromeUtilityPssKb` | {'int': 3156} |
| `desktopPssKb` | {'int': 3156} |
| `hostPssKb` | {'int': 3156} |
| `initMode` | {'str': 3156} |
| `kind` | {'str': 3156} |
| `memAvailableKb` | {'int': 3156} |
| `memTotalKb` | {'int': 3156} |
| `memoryTuning` | {'bool': 3156} |
| `otherPssKb` | {'int': 3156} |
| `processes` | {'int': 3156} |
| `pssFallbackProcesses` | {'int': 3156} |
| `pssShmemKb` | {'int': 3156} |
| `shmemKb` | {'int': 3156} |
| `systemdProcesses` | {'int': 3156} |
| `systemdPssKb` | {'int': 3156} |
| `tmpfsDevShmKb` | {'int': 3156} |
| `tmpfsOtherKb` | {'int': 3156} |
| `tmpfsRunKb` | {'int': 3156} |
| `tmpfsRunUserKb` | {'int': 3156} |
| `tmpfsTailnetKb` | {'int': 3156} |
| `tmpfsTotalUsedKb` | {'int': 3156} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3156} |
| `boundedLogPssKb` | {'int': 3156} |
| `boxNodeOtherPssKb` | {'int': 3156} |
| `boxSystemPssKb` | {'int': 3156} |
| `cookiePersistPssKb` | {'int': 3156} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3156} |
| `desktopOtherPssKb` | {'int': 3156} |
| `egressTunnelPssKb` | {'int': 3156} |
| `execDaemonPrimaryPssKb` | {'int': 3156} |
| `execDaemonWindowProcesses` | {'int': 3156} |
| `execDaemonWindowPssKb` | {'int': 3156} |
| `exitWatchPssKb` | {'int': 3156} |
| `kind` | {'str': 3156} |
| `memoryTuning` | {'bool': 3156} |
| `memoryWatchPssKb` | {'int': 3156} |
| `picomPssKb` | {'int': 3156} |
| `playwrightServerPssKb` | {'int': 3156} |
| `playwrightWorkerPssKb` | {'int': 3156} |
| `sandHostPssKb` | {'int': 3156} |
| `sessionSyncPssKb` | {'int': 3156} |
| `storeFusePssKb` | {'int': 3156} |
| `supervisorPssKb` | {'int': 3156} |
| `systemdJournaldPssKb` | {'int': 3156} |
| `systemdOtherPssKb` | {'int': 3156} |
| `trustAnchorsPssKb` | {'int': 3156} |
| `uaGovernorPssKb` | {'int': 3156} |
| `unrecognizedNodeProcesses` | {'int': 3156} |
| `unrecognizedNodePssKb` | {'int': 3156} |
| `unrecognizedOtherPssKb` | {'int': 3156} |
| `webBotAuthPssKb` | {'int': 3156} |
| `websockifyPssKb` | {'int': 3156} |
| `windowRouterPssKb` | {'int': 3156} |
| `x11vncPssKb` | {'int': 3156} |
| `xfcePanelPssKb` | {'int': 3156} |
| `xfwm4PssKb` | {'int': 3156} |
| `xvfbPssKb` | {'int': 3156} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 641} |
| `kind` | {'str': 641} |
| `source` | {'str': 641} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3156 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
