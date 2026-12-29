# sandbox_telemetry_parse — 2026-12-29 18:56:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1918234 lines=2729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1238 |
| `process_role_sample` | 1238 |
| `store_fuse_start` | 245 |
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
| `chromeBrowserPssKb` | {'int': 1238} |
| `chromeGpuPssKb` | {'int': 1238} |
| `chromeOtherPssKb` | {'int': 1238} |
| `chromeProcesses` | {'int': 1238} |
| `chromeProfiles` | {'int': 1238} |
| `chromeRendererMaxPssKb` | {'int': 1238} |
| `chromeRendererPssKb` | {'int': 1238} |
| `chromeRenderers` | {'int': 1238} |
| `chromeTabs` | {'int': 1238} |
| `chromeTabsProbedProfiles` | {'int': 1238} |
| `chromeUtilityPssKb` | {'int': 1238} |
| `desktopPssKb` | {'int': 1238} |
| `hostPssKb` | {'int': 1238} |
| `initMode` | {'str': 1238} |
| `kind` | {'str': 1238} |
| `memAvailableKb` | {'int': 1238} |
| `memTotalKb` | {'int': 1238} |
| `memoryTuning` | {'bool': 1238} |
| `otherPssKb` | {'int': 1238} |
| `processes` | {'int': 1238} |
| `pssFallbackProcesses` | {'int': 1238} |
| `pssShmemKb` | {'int': 1238} |
| `shmemKb` | {'int': 1238} |
| `systemdProcesses` | {'int': 1238} |
| `systemdPssKb` | {'int': 1238} |
| `tmpfsDevShmKb` | {'int': 1238} |
| `tmpfsOtherKb` | {'int': 1238} |
| `tmpfsRunKb` | {'int': 1238} |
| `tmpfsRunUserKb` | {'int': 1238} |
| `tmpfsTailnetKb` | {'int': 1238} |
| `tmpfsTotalUsedKb` | {'int': 1238} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1238} |
| `boundedLogPssKb` | {'int': 1238} |
| `boxNodeOtherPssKb` | {'int': 1238} |
| `boxSystemPssKb` | {'int': 1238} |
| `cookiePersistPssKb` | {'int': 1238} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1238} |
| `desktopOtherPssKb` | {'int': 1238} |
| `egressTunnelPssKb` | {'int': 1238} |
| `execDaemonPrimaryPssKb` | {'int': 1238} |
| `execDaemonWindowProcesses` | {'int': 1238} |
| `execDaemonWindowPssKb` | {'int': 1238} |
| `exitWatchPssKb` | {'int': 1238} |
| `kind` | {'str': 1238} |
| `memoryTuning` | {'bool': 1238} |
| `memoryWatchPssKb` | {'int': 1238} |
| `picomPssKb` | {'int': 1238} |
| `playwrightServerPssKb` | {'int': 1238} |
| `playwrightWorkerPssKb` | {'int': 1238} |
| `sandHostPssKb` | {'int': 1238} |
| `sessionSyncPssKb` | {'int': 1238} |
| `storeFusePssKb` | {'int': 1238} |
| `supervisorPssKb` | {'int': 1238} |
| `systemdJournaldPssKb` | {'int': 1238} |
| `systemdOtherPssKb` | {'int': 1238} |
| `trustAnchorsPssKb` | {'int': 1238} |
| `uaGovernorPssKb` | {'int': 1238} |
| `unrecognizedNodeProcesses` | {'int': 1238} |
| `unrecognizedNodePssKb` | {'int': 1238} |
| `unrecognizedOtherPssKb` | {'int': 1238} |
| `webBotAuthPssKb` | {'int': 1238} |
| `websockifyPssKb` | {'int': 1238} |
| `windowRouterPssKb` | {'int': 1238} |
| `x11vncPssKb` | {'int': 1238} |
| `xfcePanelPssKb` | {'int': 1238} |
| `xfwm4PssKb` | {'int': 1238} |
| `xvfbPssKb` | {'int': 1238} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1238 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
