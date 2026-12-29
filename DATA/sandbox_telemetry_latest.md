# sandbox_telemetry_parse — 2026-12-29 06:24:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1085676 lines=1554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 700 |
| `process_role_sample` | 700 |
| `store_fuse_start` | 146 |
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
| `chromeBrowserPssKb` | {'int': 700} |
| `chromeGpuPssKb` | {'int': 700} |
| `chromeOtherPssKb` | {'int': 700} |
| `chromeProcesses` | {'int': 700} |
| `chromeProfiles` | {'int': 700} |
| `chromeRendererMaxPssKb` | {'int': 700} |
| `chromeRendererPssKb` | {'int': 700} |
| `chromeRenderers` | {'int': 700} |
| `chromeTabs` | {'int': 700} |
| `chromeTabsProbedProfiles` | {'int': 700} |
| `chromeUtilityPssKb` | {'int': 700} |
| `desktopPssKb` | {'int': 700} |
| `hostPssKb` | {'int': 700} |
| `initMode` | {'str': 700} |
| `kind` | {'str': 700} |
| `memAvailableKb` | {'int': 700} |
| `memTotalKb` | {'int': 700} |
| `memoryTuning` | {'bool': 700} |
| `otherPssKb` | {'int': 700} |
| `processes` | {'int': 700} |
| `pssFallbackProcesses` | {'int': 700} |
| `pssShmemKb` | {'int': 700} |
| `shmemKb` | {'int': 700} |
| `systemdProcesses` | {'int': 700} |
| `systemdPssKb` | {'int': 700} |
| `tmpfsDevShmKb` | {'int': 700} |
| `tmpfsOtherKb` | {'int': 700} |
| `tmpfsRunKb` | {'int': 700} |
| `tmpfsRunUserKb` | {'int': 700} |
| `tmpfsTailnetKb` | {'int': 700} |
| `tmpfsTotalUsedKb` | {'int': 700} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 700} |
| `boundedLogPssKb` | {'int': 700} |
| `boxNodeOtherPssKb` | {'int': 700} |
| `boxSystemPssKb` | {'int': 700} |
| `cookiePersistPssKb` | {'int': 700} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 700} |
| `desktopOtherPssKb` | {'int': 700} |
| `egressTunnelPssKb` | {'int': 700} |
| `execDaemonPrimaryPssKb` | {'int': 700} |
| `execDaemonWindowProcesses` | {'int': 700} |
| `execDaemonWindowPssKb` | {'int': 700} |
| `exitWatchPssKb` | {'int': 700} |
| `kind` | {'str': 700} |
| `memoryTuning` | {'bool': 700} |
| `memoryWatchPssKb` | {'int': 700} |
| `picomPssKb` | {'int': 700} |
| `playwrightServerPssKb` | {'int': 700} |
| `playwrightWorkerPssKb` | {'int': 700} |
| `sandHostPssKb` | {'int': 700} |
| `sessionSyncPssKb` | {'int': 700} |
| `storeFusePssKb` | {'int': 700} |
| `supervisorPssKb` | {'int': 700} |
| `systemdJournaldPssKb` | {'int': 700} |
| `systemdOtherPssKb` | {'int': 700} |
| `trustAnchorsPssKb` | {'int': 700} |
| `uaGovernorPssKb` | {'int': 700} |
| `unrecognizedNodeProcesses` | {'int': 700} |
| `unrecognizedNodePssKb` | {'int': 700} |
| `unrecognizedOtherPssKb` | {'int': 700} |
| `webBotAuthPssKb` | {'int': 700} |
| `websockifyPssKb` | {'int': 700} |
| `windowRouterPssKb` | {'int': 700} |
| `x11vncPssKb` | {'int': 700} |
| `xfcePanelPssKb` | {'int': 700} |
| `xfwm4PssKb` | {'int': 700} |
| `xvfbPssKb` | {'int': 700} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=700 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
