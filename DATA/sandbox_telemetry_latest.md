# sandbox_telemetry_parse — 2026-12-29 06:42:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1113302 lines=1590
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 718 |
| `process_role_sample` | 718 |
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
| `chromeBrowserPssKb` | {'int': 718} |
| `chromeGpuPssKb` | {'int': 718} |
| `chromeOtherPssKb` | {'int': 718} |
| `chromeProcesses` | {'int': 718} |
| `chromeProfiles` | {'int': 718} |
| `chromeRendererMaxPssKb` | {'int': 718} |
| `chromeRendererPssKb` | {'int': 718} |
| `chromeRenderers` | {'int': 718} |
| `chromeTabs` | {'int': 718} |
| `chromeTabsProbedProfiles` | {'int': 718} |
| `chromeUtilityPssKb` | {'int': 718} |
| `desktopPssKb` | {'int': 718} |
| `hostPssKb` | {'int': 718} |
| `initMode` | {'str': 718} |
| `kind` | {'str': 718} |
| `memAvailableKb` | {'int': 718} |
| `memTotalKb` | {'int': 718} |
| `memoryTuning` | {'bool': 718} |
| `otherPssKb` | {'int': 718} |
| `processes` | {'int': 718} |
| `pssFallbackProcesses` | {'int': 718} |
| `pssShmemKb` | {'int': 718} |
| `shmemKb` | {'int': 718} |
| `systemdProcesses` | {'int': 718} |
| `systemdPssKb` | {'int': 718} |
| `tmpfsDevShmKb` | {'int': 718} |
| `tmpfsOtherKb` | {'int': 718} |
| `tmpfsRunKb` | {'int': 718} |
| `tmpfsRunUserKb` | {'int': 718} |
| `tmpfsTailnetKb` | {'int': 718} |
| `tmpfsTotalUsedKb` | {'int': 718} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 718} |
| `boundedLogPssKb` | {'int': 718} |
| `boxNodeOtherPssKb` | {'int': 718} |
| `boxSystemPssKb` | {'int': 718} |
| `cookiePersistPssKb` | {'int': 718} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 718} |
| `desktopOtherPssKb` | {'int': 718} |
| `egressTunnelPssKb` | {'int': 718} |
| `execDaemonPrimaryPssKb` | {'int': 718} |
| `execDaemonWindowProcesses` | {'int': 718} |
| `execDaemonWindowPssKb` | {'int': 718} |
| `exitWatchPssKb` | {'int': 718} |
| `kind` | {'str': 718} |
| `memoryTuning` | {'bool': 718} |
| `memoryWatchPssKb` | {'int': 718} |
| `picomPssKb` | {'int': 718} |
| `playwrightServerPssKb` | {'int': 718} |
| `playwrightWorkerPssKb` | {'int': 718} |
| `sandHostPssKb` | {'int': 718} |
| `sessionSyncPssKb` | {'int': 718} |
| `storeFusePssKb` | {'int': 718} |
| `supervisorPssKb` | {'int': 718} |
| `systemdJournaldPssKb` | {'int': 718} |
| `systemdOtherPssKb` | {'int': 718} |
| `trustAnchorsPssKb` | {'int': 718} |
| `uaGovernorPssKb` | {'int': 718} |
| `unrecognizedNodeProcesses` | {'int': 718} |
| `unrecognizedNodePssKb` | {'int': 718} |
| `unrecognizedOtherPssKb` | {'int': 718} |
| `webBotAuthPssKb` | {'int': 718} |
| `websockifyPssKb` | {'int': 718} |
| `windowRouterPssKb` | {'int': 718} |
| `x11vncPssKb` | {'int': 718} |
| `xfcePanelPssKb` | {'int': 718} |
| `xfwm4PssKb` | {'int': 718} |
| `xvfbPssKb` | {'int': 718} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=718 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
