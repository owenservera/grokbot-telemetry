# sandbox_telemetry_parse — 2026-12-28 19:52:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=369631 lines=536
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 238 |
| `process_role_sample` | 238 |
| `store_fuse_start` | 52 |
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
| `chromeBrowserPssKb` | {'int': 238} |
| `chromeGpuPssKb` | {'int': 238} |
| `chromeOtherPssKb` | {'int': 238} |
| `chromeProcesses` | {'int': 238} |
| `chromeProfiles` | {'int': 238} |
| `chromeRendererMaxPssKb` | {'int': 238} |
| `chromeRendererPssKb` | {'int': 238} |
| `chromeRenderers` | {'int': 238} |
| `chromeTabs` | {'int': 238} |
| `chromeTabsProbedProfiles` | {'int': 238} |
| `chromeUtilityPssKb` | {'int': 238} |
| `desktopPssKb` | {'int': 238} |
| `hostPssKb` | {'int': 238} |
| `initMode` | {'str': 238} |
| `kind` | {'str': 238} |
| `memAvailableKb` | {'int': 238} |
| `memTotalKb` | {'int': 238} |
| `memoryTuning` | {'bool': 238} |
| `otherPssKb` | {'int': 238} |
| `processes` | {'int': 238} |
| `pssFallbackProcesses` | {'int': 238} |
| `pssShmemKb` | {'int': 238} |
| `shmemKb` | {'int': 238} |
| `systemdProcesses` | {'int': 238} |
| `systemdPssKb` | {'int': 238} |
| `tmpfsDevShmKb` | {'int': 238} |
| `tmpfsOtherKb` | {'int': 238} |
| `tmpfsRunKb` | {'int': 238} |
| `tmpfsRunUserKb` | {'int': 238} |
| `tmpfsTailnetKb` | {'int': 238} |
| `tmpfsTotalUsedKb` | {'int': 238} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 238} |
| `boundedLogPssKb` | {'int': 238} |
| `boxNodeOtherPssKb` | {'int': 238} |
| `boxSystemPssKb` | {'int': 238} |
| `cookiePersistPssKb` | {'int': 238} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 238} |
| `desktopOtherPssKb` | {'int': 238} |
| `egressTunnelPssKb` | {'int': 238} |
| `execDaemonPrimaryPssKb` | {'int': 238} |
| `execDaemonWindowProcesses` | {'int': 238} |
| `execDaemonWindowPssKb` | {'int': 238} |
| `exitWatchPssKb` | {'int': 238} |
| `kind` | {'str': 238} |
| `memoryTuning` | {'bool': 238} |
| `memoryWatchPssKb` | {'int': 238} |
| `picomPssKb` | {'int': 238} |
| `playwrightServerPssKb` | {'int': 238} |
| `playwrightWorkerPssKb` | {'int': 238} |
| `sandHostPssKb` | {'int': 238} |
| `sessionSyncPssKb` | {'int': 238} |
| `storeFusePssKb` | {'int': 238} |
| `supervisorPssKb` | {'int': 238} |
| `systemdJournaldPssKb` | {'int': 238} |
| `systemdOtherPssKb` | {'int': 238} |
| `trustAnchorsPssKb` | {'int': 238} |
| `uaGovernorPssKb` | {'int': 238} |
| `unrecognizedNodeProcesses` | {'int': 238} |
| `unrecognizedNodePssKb` | {'int': 238} |
| `unrecognizedOtherPssKb` | {'int': 238} |
| `webBotAuthPssKb` | {'int': 238} |
| `websockifyPssKb` | {'int': 238} |
| `windowRouterPssKb` | {'int': 238} |
| `x11vncPssKb` | {'int': 238} |
| `xfcePanelPssKb` | {'int': 238} |
| `xfwm4PssKb` | {'int': 238} |
| `xvfbPssKb` | {'int': 238} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 52} |
| `kind` | {'str': 52} |
| `source` | {'str': 52} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=238 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
