# sandbox_telemetry_parse — 2026-12-30 12:19:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3079617 lines=4371
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1988 |
| `process_role_sample` | 1988 |
| `store_fuse_start` | 387 |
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
| `chromeBrowserPssKb` | {'int': 1988} |
| `chromeGpuPssKb` | {'int': 1988} |
| `chromeOtherPssKb` | {'int': 1988} |
| `chromeProcesses` | {'int': 1988} |
| `chromeProfiles` | {'int': 1988} |
| `chromeRendererMaxPssKb` | {'int': 1988} |
| `chromeRendererPssKb` | {'int': 1988} |
| `chromeRenderers` | {'int': 1988} |
| `chromeTabs` | {'int': 1988} |
| `chromeTabsProbedProfiles` | {'int': 1988} |
| `chromeUtilityPssKb` | {'int': 1988} |
| `desktopPssKb` | {'int': 1988} |
| `hostPssKb` | {'int': 1988} |
| `initMode` | {'str': 1988} |
| `kind` | {'str': 1988} |
| `memAvailableKb` | {'int': 1988} |
| `memTotalKb` | {'int': 1988} |
| `memoryTuning` | {'bool': 1988} |
| `otherPssKb` | {'int': 1988} |
| `processes` | {'int': 1988} |
| `pssFallbackProcesses` | {'int': 1988} |
| `pssShmemKb` | {'int': 1988} |
| `shmemKb` | {'int': 1988} |
| `systemdProcesses` | {'int': 1988} |
| `systemdPssKb` | {'int': 1988} |
| `tmpfsDevShmKb` | {'int': 1988} |
| `tmpfsOtherKb` | {'int': 1988} |
| `tmpfsRunKb` | {'int': 1988} |
| `tmpfsRunUserKb` | {'int': 1988} |
| `tmpfsTailnetKb` | {'int': 1988} |
| `tmpfsTotalUsedKb` | {'int': 1988} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1988} |
| `boundedLogPssKb` | {'int': 1988} |
| `boxNodeOtherPssKb` | {'int': 1988} |
| `boxSystemPssKb` | {'int': 1988} |
| `cookiePersistPssKb` | {'int': 1988} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1988} |
| `desktopOtherPssKb` | {'int': 1988} |
| `egressTunnelPssKb` | {'int': 1988} |
| `execDaemonPrimaryPssKb` | {'int': 1988} |
| `execDaemonWindowProcesses` | {'int': 1988} |
| `execDaemonWindowPssKb` | {'int': 1988} |
| `exitWatchPssKb` | {'int': 1988} |
| `kind` | {'str': 1988} |
| `memoryTuning` | {'bool': 1988} |
| `memoryWatchPssKb` | {'int': 1988} |
| `picomPssKb` | {'int': 1988} |
| `playwrightServerPssKb` | {'int': 1988} |
| `playwrightWorkerPssKb` | {'int': 1988} |
| `sandHostPssKb` | {'int': 1988} |
| `sessionSyncPssKb` | {'int': 1988} |
| `storeFusePssKb` | {'int': 1988} |
| `supervisorPssKb` | {'int': 1988} |
| `systemdJournaldPssKb` | {'int': 1988} |
| `systemdOtherPssKb` | {'int': 1988} |
| `trustAnchorsPssKb` | {'int': 1988} |
| `uaGovernorPssKb` | {'int': 1988} |
| `unrecognizedNodeProcesses` | {'int': 1988} |
| `unrecognizedNodePssKb` | {'int': 1988} |
| `unrecognizedOtherPssKb` | {'int': 1988} |
| `webBotAuthPssKb` | {'int': 1988} |
| `websockifyPssKb` | {'int': 1988} |
| `windowRouterPssKb` | {'int': 1988} |
| `x11vncPssKb` | {'int': 1988} |
| `xfcePanelPssKb` | {'int': 1988} |
| `xfwm4PssKb` | {'int': 1988} |
| `xvfbPssKb` | {'int': 1988} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 387} |
| `kind` | {'str': 387} |
| `source` | {'str': 387} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1988 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
