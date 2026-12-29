# sandbox_telemetry_parse — 2026-12-29 13:30:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1556123 lines=2218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1004 |
| `process_role_sample` | 1004 |
| `store_fuse_start` | 202 |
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
| `chromeBrowserPssKb` | {'int': 1004} |
| `chromeGpuPssKb` | {'int': 1004} |
| `chromeOtherPssKb` | {'int': 1004} |
| `chromeProcesses` | {'int': 1004} |
| `chromeProfiles` | {'int': 1004} |
| `chromeRendererMaxPssKb` | {'int': 1004} |
| `chromeRendererPssKb` | {'int': 1004} |
| `chromeRenderers` | {'int': 1004} |
| `chromeTabs` | {'int': 1004} |
| `chromeTabsProbedProfiles` | {'int': 1004} |
| `chromeUtilityPssKb` | {'int': 1004} |
| `desktopPssKb` | {'int': 1004} |
| `hostPssKb` | {'int': 1004} |
| `initMode` | {'str': 1004} |
| `kind` | {'str': 1004} |
| `memAvailableKb` | {'int': 1004} |
| `memTotalKb` | {'int': 1004} |
| `memoryTuning` | {'bool': 1004} |
| `otherPssKb` | {'int': 1004} |
| `processes` | {'int': 1004} |
| `pssFallbackProcesses` | {'int': 1004} |
| `pssShmemKb` | {'int': 1004} |
| `shmemKb` | {'int': 1004} |
| `systemdProcesses` | {'int': 1004} |
| `systemdPssKb` | {'int': 1004} |
| `tmpfsDevShmKb` | {'int': 1004} |
| `tmpfsOtherKb` | {'int': 1004} |
| `tmpfsRunKb` | {'int': 1004} |
| `tmpfsRunUserKb` | {'int': 1004} |
| `tmpfsTailnetKb` | {'int': 1004} |
| `tmpfsTotalUsedKb` | {'int': 1004} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1004} |
| `boundedLogPssKb` | {'int': 1004} |
| `boxNodeOtherPssKb` | {'int': 1004} |
| `boxSystemPssKb` | {'int': 1004} |
| `cookiePersistPssKb` | {'int': 1004} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1004} |
| `desktopOtherPssKb` | {'int': 1004} |
| `egressTunnelPssKb` | {'int': 1004} |
| `execDaemonPrimaryPssKb` | {'int': 1004} |
| `execDaemonWindowProcesses` | {'int': 1004} |
| `execDaemonWindowPssKb` | {'int': 1004} |
| `exitWatchPssKb` | {'int': 1004} |
| `kind` | {'str': 1004} |
| `memoryTuning` | {'bool': 1004} |
| `memoryWatchPssKb` | {'int': 1004} |
| `picomPssKb` | {'int': 1004} |
| `playwrightServerPssKb` | {'int': 1004} |
| `playwrightWorkerPssKb` | {'int': 1004} |
| `sandHostPssKb` | {'int': 1004} |
| `sessionSyncPssKb` | {'int': 1004} |
| `storeFusePssKb` | {'int': 1004} |
| `supervisorPssKb` | {'int': 1004} |
| `systemdJournaldPssKb` | {'int': 1004} |
| `systemdOtherPssKb` | {'int': 1004} |
| `trustAnchorsPssKb` | {'int': 1004} |
| `uaGovernorPssKb` | {'int': 1004} |
| `unrecognizedNodeProcesses` | {'int': 1004} |
| `unrecognizedNodePssKb` | {'int': 1004} |
| `unrecognizedOtherPssKb` | {'int': 1004} |
| `webBotAuthPssKb` | {'int': 1004} |
| `websockifyPssKb` | {'int': 1004} |
| `windowRouterPssKb` | {'int': 1004} |
| `x11vncPssKb` | {'int': 1004} |
| `xfcePanelPssKb` | {'int': 1004} |
| `xfwm4PssKb` | {'int': 1004} |
| `xvfbPssKb` | {'int': 1004} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 202} |
| `kind` | {'str': 202} |
| `source` | {'str': 202} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1004 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
