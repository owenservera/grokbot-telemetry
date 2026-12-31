# sandbox_telemetry_parse — 2026-12-31 12:56:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4682986 lines=6665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3022 |
| `process_role_sample` | 3022 |
| `store_fuse_start` | 609 |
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
| `chromeBrowserPssKb` | {'int': 3022} |
| `chromeGpuPssKb` | {'int': 3022} |
| `chromeOtherPssKb` | {'int': 3022} |
| `chromeProcesses` | {'int': 3022} |
| `chromeProfiles` | {'int': 3022} |
| `chromeRendererMaxPssKb` | {'int': 3022} |
| `chromeRendererPssKb` | {'int': 3022} |
| `chromeRenderers` | {'int': 3022} |
| `chromeTabs` | {'int': 3022} |
| `chromeTabsProbedProfiles` | {'int': 3022} |
| `chromeUtilityPssKb` | {'int': 3022} |
| `desktopPssKb` | {'int': 3022} |
| `hostPssKb` | {'int': 3022} |
| `initMode` | {'str': 3022} |
| `kind` | {'str': 3022} |
| `memAvailableKb` | {'int': 3022} |
| `memTotalKb` | {'int': 3022} |
| `memoryTuning` | {'bool': 3022} |
| `otherPssKb` | {'int': 3022} |
| `processes` | {'int': 3022} |
| `pssFallbackProcesses` | {'int': 3022} |
| `pssShmemKb` | {'int': 3022} |
| `shmemKb` | {'int': 3022} |
| `systemdProcesses` | {'int': 3022} |
| `systemdPssKb` | {'int': 3022} |
| `tmpfsDevShmKb` | {'int': 3022} |
| `tmpfsOtherKb` | {'int': 3022} |
| `tmpfsRunKb` | {'int': 3022} |
| `tmpfsRunUserKb` | {'int': 3022} |
| `tmpfsTailnetKb` | {'int': 3022} |
| `tmpfsTotalUsedKb` | {'int': 3022} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3022} |
| `boundedLogPssKb` | {'int': 3022} |
| `boxNodeOtherPssKb` | {'int': 3022} |
| `boxSystemPssKb` | {'int': 3022} |
| `cookiePersistPssKb` | {'int': 3022} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3022} |
| `desktopOtherPssKb` | {'int': 3022} |
| `egressTunnelPssKb` | {'int': 3022} |
| `execDaemonPrimaryPssKb` | {'int': 3022} |
| `execDaemonWindowProcesses` | {'int': 3022} |
| `execDaemonWindowPssKb` | {'int': 3022} |
| `exitWatchPssKb` | {'int': 3022} |
| `kind` | {'str': 3022} |
| `memoryTuning` | {'bool': 3022} |
| `memoryWatchPssKb` | {'int': 3022} |
| `picomPssKb` | {'int': 3022} |
| `playwrightServerPssKb` | {'int': 3022} |
| `playwrightWorkerPssKb` | {'int': 3022} |
| `sandHostPssKb` | {'int': 3022} |
| `sessionSyncPssKb` | {'int': 3022} |
| `storeFusePssKb` | {'int': 3022} |
| `supervisorPssKb` | {'int': 3022} |
| `systemdJournaldPssKb` | {'int': 3022} |
| `systemdOtherPssKb` | {'int': 3022} |
| `trustAnchorsPssKb` | {'int': 3022} |
| `uaGovernorPssKb` | {'int': 3022} |
| `unrecognizedNodeProcesses` | {'int': 3022} |
| `unrecognizedNodePssKb` | {'int': 3022} |
| `unrecognizedOtherPssKb` | {'int': 3022} |
| `webBotAuthPssKb` | {'int': 3022} |
| `websockifyPssKb` | {'int': 3022} |
| `windowRouterPssKb` | {'int': 3022} |
| `x11vncPssKb` | {'int': 3022} |
| `xfcePanelPssKb` | {'int': 3022} |
| `xfwm4PssKb` | {'int': 3022} |
| `xvfbPssKb` | {'int': 3022} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 609} |
| `kind` | {'str': 609} |
| `source` | {'str': 609} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3022 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
