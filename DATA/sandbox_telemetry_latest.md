# sandbox_telemetry_parse — 2026-12-29 16:56:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1783756 lines=2542
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1151 |
| `process_role_sample` | 1151 |
| `store_fuse_start` | 232 |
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
| `chromeBrowserPssKb` | {'int': 1151} |
| `chromeGpuPssKb` | {'int': 1151} |
| `chromeOtherPssKb` | {'int': 1151} |
| `chromeProcesses` | {'int': 1151} |
| `chromeProfiles` | {'int': 1151} |
| `chromeRendererMaxPssKb` | {'int': 1151} |
| `chromeRendererPssKb` | {'int': 1151} |
| `chromeRenderers` | {'int': 1151} |
| `chromeTabs` | {'int': 1151} |
| `chromeTabsProbedProfiles` | {'int': 1151} |
| `chromeUtilityPssKb` | {'int': 1151} |
| `desktopPssKb` | {'int': 1151} |
| `hostPssKb` | {'int': 1151} |
| `initMode` | {'str': 1151} |
| `kind` | {'str': 1151} |
| `memAvailableKb` | {'int': 1151} |
| `memTotalKb` | {'int': 1151} |
| `memoryTuning` | {'bool': 1151} |
| `otherPssKb` | {'int': 1151} |
| `processes` | {'int': 1151} |
| `pssFallbackProcesses` | {'int': 1151} |
| `pssShmemKb` | {'int': 1151} |
| `shmemKb` | {'int': 1151} |
| `systemdProcesses` | {'int': 1151} |
| `systemdPssKb` | {'int': 1151} |
| `tmpfsDevShmKb` | {'int': 1151} |
| `tmpfsOtherKb` | {'int': 1151} |
| `tmpfsRunKb` | {'int': 1151} |
| `tmpfsRunUserKb` | {'int': 1151} |
| `tmpfsTailnetKb` | {'int': 1151} |
| `tmpfsTotalUsedKb` | {'int': 1151} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1151} |
| `boundedLogPssKb` | {'int': 1151} |
| `boxNodeOtherPssKb` | {'int': 1151} |
| `boxSystemPssKb` | {'int': 1151} |
| `cookiePersistPssKb` | {'int': 1151} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1151} |
| `desktopOtherPssKb` | {'int': 1151} |
| `egressTunnelPssKb` | {'int': 1151} |
| `execDaemonPrimaryPssKb` | {'int': 1151} |
| `execDaemonWindowProcesses` | {'int': 1151} |
| `execDaemonWindowPssKb` | {'int': 1151} |
| `exitWatchPssKb` | {'int': 1151} |
| `kind` | {'str': 1151} |
| `memoryTuning` | {'bool': 1151} |
| `memoryWatchPssKb` | {'int': 1151} |
| `picomPssKb` | {'int': 1151} |
| `playwrightServerPssKb` | {'int': 1151} |
| `playwrightWorkerPssKb` | {'int': 1151} |
| `sandHostPssKb` | {'int': 1151} |
| `sessionSyncPssKb` | {'int': 1151} |
| `storeFusePssKb` | {'int': 1151} |
| `supervisorPssKb` | {'int': 1151} |
| `systemdJournaldPssKb` | {'int': 1151} |
| `systemdOtherPssKb` | {'int': 1151} |
| `trustAnchorsPssKb` | {'int': 1151} |
| `uaGovernorPssKb` | {'int': 1151} |
| `unrecognizedNodeProcesses` | {'int': 1151} |
| `unrecognizedNodePssKb` | {'int': 1151} |
| `unrecognizedOtherPssKb` | {'int': 1151} |
| `webBotAuthPssKb` | {'int': 1151} |
| `websockifyPssKb` | {'int': 1151} |
| `windowRouterPssKb` | {'int': 1151} |
| `x11vncPssKb` | {'int': 1151} |
| `xfcePanelPssKb` | {'int': 1151} |
| `xfwm4PssKb` | {'int': 1151} |
| `xvfbPssKb` | {'int': 1151} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 232} |
| `kind` | {'str': 232} |
| `source` | {'str': 232} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1151 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
