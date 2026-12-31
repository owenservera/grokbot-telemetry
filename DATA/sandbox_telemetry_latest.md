# sandbox_telemetry_parse — 2026-12-31 22:23:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5271712 lines=7521
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3401 |
| `process_role_sample` | 3401 |
| `store_fuse_start` | 707 |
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
| `chromeBrowserPssKb` | {'int': 3401} |
| `chromeGpuPssKb` | {'int': 3401} |
| `chromeOtherPssKb` | {'int': 3401} |
| `chromeProcesses` | {'int': 3401} |
| `chromeProfiles` | {'int': 3401} |
| `chromeRendererMaxPssKb` | {'int': 3401} |
| `chromeRendererPssKb` | {'int': 3401} |
| `chromeRenderers` | {'int': 3401} |
| `chromeTabs` | {'int': 3401} |
| `chromeTabsProbedProfiles` | {'int': 3401} |
| `chromeUtilityPssKb` | {'int': 3401} |
| `desktopPssKb` | {'int': 3401} |
| `hostPssKb` | {'int': 3401} |
| `initMode` | {'str': 3401} |
| `kind` | {'str': 3401} |
| `memAvailableKb` | {'int': 3401} |
| `memTotalKb` | {'int': 3401} |
| `memoryTuning` | {'bool': 3401} |
| `otherPssKb` | {'int': 3401} |
| `processes` | {'int': 3401} |
| `pssFallbackProcesses` | {'int': 3401} |
| `pssShmemKb` | {'int': 3401} |
| `shmemKb` | {'int': 3401} |
| `systemdProcesses` | {'int': 3401} |
| `systemdPssKb` | {'int': 3401} |
| `tmpfsDevShmKb` | {'int': 3401} |
| `tmpfsOtherKb` | {'int': 3401} |
| `tmpfsRunKb` | {'int': 3401} |
| `tmpfsRunUserKb` | {'int': 3401} |
| `tmpfsTailnetKb` | {'int': 3401} |
| `tmpfsTotalUsedKb` | {'int': 3401} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3401} |
| `boundedLogPssKb` | {'int': 3401} |
| `boxNodeOtherPssKb` | {'int': 3401} |
| `boxSystemPssKb` | {'int': 3401} |
| `cookiePersistPssKb` | {'int': 3401} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3401} |
| `desktopOtherPssKb` | {'int': 3401} |
| `egressTunnelPssKb` | {'int': 3401} |
| `execDaemonPrimaryPssKb` | {'int': 3401} |
| `execDaemonWindowProcesses` | {'int': 3401} |
| `execDaemonWindowPssKb` | {'int': 3401} |
| `exitWatchPssKb` | {'int': 3401} |
| `kind` | {'str': 3401} |
| `memoryTuning` | {'bool': 3401} |
| `memoryWatchPssKb` | {'int': 3401} |
| `picomPssKb` | {'int': 3401} |
| `playwrightServerPssKb` | {'int': 3401} |
| `playwrightWorkerPssKb` | {'int': 3401} |
| `sandHostPssKb` | {'int': 3401} |
| `sessionSyncPssKb` | {'int': 3401} |
| `storeFusePssKb` | {'int': 3401} |
| `supervisorPssKb` | {'int': 3401} |
| `systemdJournaldPssKb` | {'int': 3401} |
| `systemdOtherPssKb` | {'int': 3401} |
| `trustAnchorsPssKb` | {'int': 3401} |
| `uaGovernorPssKb` | {'int': 3401} |
| `unrecognizedNodeProcesses` | {'int': 3401} |
| `unrecognizedNodePssKb` | {'int': 3401} |
| `unrecognizedOtherPssKb` | {'int': 3401} |
| `webBotAuthPssKb` | {'int': 3401} |
| `websockifyPssKb` | {'int': 3401} |
| `windowRouterPssKb` | {'int': 3401} |
| `x11vncPssKb` | {'int': 3401} |
| `xfcePanelPssKb` | {'int': 3401} |
| `xfwm4PssKb` | {'int': 3401} |
| `xvfbPssKb` | {'int': 3401} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 707} |
| `kind` | {'str': 707} |
| `source` | {'str': 707} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3401 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
