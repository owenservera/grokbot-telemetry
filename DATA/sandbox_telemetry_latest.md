# sandbox_telemetry_parse — 2026-12-29 14:22:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1601320 lines=2286
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1033 |
| `process_role_sample` | 1033 |
| `store_fuse_start` | 212 |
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
| `chromeBrowserPssKb` | {'int': 1033} |
| `chromeGpuPssKb` | {'int': 1033} |
| `chromeOtherPssKb` | {'int': 1033} |
| `chromeProcesses` | {'int': 1033} |
| `chromeProfiles` | {'int': 1033} |
| `chromeRendererMaxPssKb` | {'int': 1033} |
| `chromeRendererPssKb` | {'int': 1033} |
| `chromeRenderers` | {'int': 1033} |
| `chromeTabs` | {'int': 1033} |
| `chromeTabsProbedProfiles` | {'int': 1033} |
| `chromeUtilityPssKb` | {'int': 1033} |
| `desktopPssKb` | {'int': 1033} |
| `hostPssKb` | {'int': 1033} |
| `initMode` | {'str': 1033} |
| `kind` | {'str': 1033} |
| `memAvailableKb` | {'int': 1033} |
| `memTotalKb` | {'int': 1033} |
| `memoryTuning` | {'bool': 1033} |
| `otherPssKb` | {'int': 1033} |
| `processes` | {'int': 1033} |
| `pssFallbackProcesses` | {'int': 1033} |
| `pssShmemKb` | {'int': 1033} |
| `shmemKb` | {'int': 1033} |
| `systemdProcesses` | {'int': 1033} |
| `systemdPssKb` | {'int': 1033} |
| `tmpfsDevShmKb` | {'int': 1033} |
| `tmpfsOtherKb` | {'int': 1033} |
| `tmpfsRunKb` | {'int': 1033} |
| `tmpfsRunUserKb` | {'int': 1033} |
| `tmpfsTailnetKb` | {'int': 1033} |
| `tmpfsTotalUsedKb` | {'int': 1033} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1033} |
| `boundedLogPssKb` | {'int': 1033} |
| `boxNodeOtherPssKb` | {'int': 1033} |
| `boxSystemPssKb` | {'int': 1033} |
| `cookiePersistPssKb` | {'int': 1033} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1033} |
| `desktopOtherPssKb` | {'int': 1033} |
| `egressTunnelPssKb` | {'int': 1033} |
| `execDaemonPrimaryPssKb` | {'int': 1033} |
| `execDaemonWindowProcesses` | {'int': 1033} |
| `execDaemonWindowPssKb` | {'int': 1033} |
| `exitWatchPssKb` | {'int': 1033} |
| `kind` | {'str': 1033} |
| `memoryTuning` | {'bool': 1033} |
| `memoryWatchPssKb` | {'int': 1033} |
| `picomPssKb` | {'int': 1033} |
| `playwrightServerPssKb` | {'int': 1033} |
| `playwrightWorkerPssKb` | {'int': 1033} |
| `sandHostPssKb` | {'int': 1033} |
| `sessionSyncPssKb` | {'int': 1033} |
| `storeFusePssKb` | {'int': 1033} |
| `supervisorPssKb` | {'int': 1033} |
| `systemdJournaldPssKb` | {'int': 1033} |
| `systemdOtherPssKb` | {'int': 1033} |
| `trustAnchorsPssKb` | {'int': 1033} |
| `uaGovernorPssKb` | {'int': 1033} |
| `unrecognizedNodeProcesses` | {'int': 1033} |
| `unrecognizedNodePssKb` | {'int': 1033} |
| `unrecognizedOtherPssKb` | {'int': 1033} |
| `webBotAuthPssKb` | {'int': 1033} |
| `websockifyPssKb` | {'int': 1033} |
| `windowRouterPssKb` | {'int': 1033} |
| `x11vncPssKb` | {'int': 1033} |
| `xfcePanelPssKb` | {'int': 1033} |
| `xfwm4PssKb` | {'int': 1033} |
| `xvfbPssKb` | {'int': 1033} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 212} |
| `kind` | {'str': 212} |
| `source` | {'str': 212} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1033 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
