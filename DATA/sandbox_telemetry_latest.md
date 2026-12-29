# sandbox_telemetry_parse — 2026-12-29 05:20:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1024982 lines=1464
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 661 |
| `process_role_sample` | 661 |
| `store_fuse_start` | 134 |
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
| `chromeBrowserPssKb` | {'int': 661} |
| `chromeGpuPssKb` | {'int': 661} |
| `chromeOtherPssKb` | {'int': 661} |
| `chromeProcesses` | {'int': 661} |
| `chromeProfiles` | {'int': 661} |
| `chromeRendererMaxPssKb` | {'int': 661} |
| `chromeRendererPssKb` | {'int': 661} |
| `chromeRenderers` | {'int': 661} |
| `chromeTabs` | {'int': 661} |
| `chromeTabsProbedProfiles` | {'int': 661} |
| `chromeUtilityPssKb` | {'int': 661} |
| `desktopPssKb` | {'int': 661} |
| `hostPssKb` | {'int': 661} |
| `initMode` | {'str': 661} |
| `kind` | {'str': 661} |
| `memAvailableKb` | {'int': 661} |
| `memTotalKb` | {'int': 661} |
| `memoryTuning` | {'bool': 661} |
| `otherPssKb` | {'int': 661} |
| `processes` | {'int': 661} |
| `pssFallbackProcesses` | {'int': 661} |
| `pssShmemKb` | {'int': 661} |
| `shmemKb` | {'int': 661} |
| `systemdProcesses` | {'int': 661} |
| `systemdPssKb` | {'int': 661} |
| `tmpfsDevShmKb` | {'int': 661} |
| `tmpfsOtherKb` | {'int': 661} |
| `tmpfsRunKb` | {'int': 661} |
| `tmpfsRunUserKb` | {'int': 661} |
| `tmpfsTailnetKb` | {'int': 661} |
| `tmpfsTotalUsedKb` | {'int': 661} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 661} |
| `boundedLogPssKb` | {'int': 661} |
| `boxNodeOtherPssKb` | {'int': 661} |
| `boxSystemPssKb` | {'int': 661} |
| `cookiePersistPssKb` | {'int': 661} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 661} |
| `desktopOtherPssKb` | {'int': 661} |
| `egressTunnelPssKb` | {'int': 661} |
| `execDaemonPrimaryPssKb` | {'int': 661} |
| `execDaemonWindowProcesses` | {'int': 661} |
| `execDaemonWindowPssKb` | {'int': 661} |
| `exitWatchPssKb` | {'int': 661} |
| `kind` | {'str': 661} |
| `memoryTuning` | {'bool': 661} |
| `memoryWatchPssKb` | {'int': 661} |
| `picomPssKb` | {'int': 661} |
| `playwrightServerPssKb` | {'int': 661} |
| `playwrightWorkerPssKb` | {'int': 661} |
| `sandHostPssKb` | {'int': 661} |
| `sessionSyncPssKb` | {'int': 661} |
| `storeFusePssKb` | {'int': 661} |
| `supervisorPssKb` | {'int': 661} |
| `systemdJournaldPssKb` | {'int': 661} |
| `systemdOtherPssKb` | {'int': 661} |
| `trustAnchorsPssKb` | {'int': 661} |
| `uaGovernorPssKb` | {'int': 661} |
| `unrecognizedNodeProcesses` | {'int': 661} |
| `unrecognizedNodePssKb` | {'int': 661} |
| `unrecognizedOtherPssKb` | {'int': 661} |
| `webBotAuthPssKb` | {'int': 661} |
| `websockifyPssKb` | {'int': 661} |
| `windowRouterPssKb` | {'int': 661} |
| `x11vncPssKb` | {'int': 661} |
| `xfcePanelPssKb` | {'int': 661} |
| `xfwm4PssKb` | {'int': 661} |
| `xvfbPssKb` | {'int': 661} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 134} |
| `kind` | {'str': 134} |
| `source` | {'str': 134} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=661 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
