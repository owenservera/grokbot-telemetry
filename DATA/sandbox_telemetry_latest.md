# sandbox_telemetry_parse — 2026-12-31 12:13:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4642410 lines=6604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2996 |
| `process_role_sample` | 2996 |
| `store_fuse_start` | 600 |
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
| `chromeBrowserPssKb` | {'int': 2996} |
| `chromeGpuPssKb` | {'int': 2996} |
| `chromeOtherPssKb` | {'int': 2996} |
| `chromeProcesses` | {'int': 2996} |
| `chromeProfiles` | {'int': 2996} |
| `chromeRendererMaxPssKb` | {'int': 2996} |
| `chromeRendererPssKb` | {'int': 2996} |
| `chromeRenderers` | {'int': 2996} |
| `chromeTabs` | {'int': 2996} |
| `chromeTabsProbedProfiles` | {'int': 2996} |
| `chromeUtilityPssKb` | {'int': 2996} |
| `desktopPssKb` | {'int': 2996} |
| `hostPssKb` | {'int': 2996} |
| `initMode` | {'str': 2996} |
| `kind` | {'str': 2996} |
| `memAvailableKb` | {'int': 2996} |
| `memTotalKb` | {'int': 2996} |
| `memoryTuning` | {'bool': 2996} |
| `otherPssKb` | {'int': 2996} |
| `processes` | {'int': 2996} |
| `pssFallbackProcesses` | {'int': 2996} |
| `pssShmemKb` | {'int': 2996} |
| `shmemKb` | {'int': 2996} |
| `systemdProcesses` | {'int': 2996} |
| `systemdPssKb` | {'int': 2996} |
| `tmpfsDevShmKb` | {'int': 2996} |
| `tmpfsOtherKb` | {'int': 2996} |
| `tmpfsRunKb` | {'int': 2996} |
| `tmpfsRunUserKb` | {'int': 2996} |
| `tmpfsTailnetKb` | {'int': 2996} |
| `tmpfsTotalUsedKb` | {'int': 2996} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2996} |
| `boundedLogPssKb` | {'int': 2996} |
| `boxNodeOtherPssKb` | {'int': 2996} |
| `boxSystemPssKb` | {'int': 2996} |
| `cookiePersistPssKb` | {'int': 2996} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2996} |
| `desktopOtherPssKb` | {'int': 2996} |
| `egressTunnelPssKb` | {'int': 2996} |
| `execDaemonPrimaryPssKb` | {'int': 2996} |
| `execDaemonWindowProcesses` | {'int': 2996} |
| `execDaemonWindowPssKb` | {'int': 2996} |
| `exitWatchPssKb` | {'int': 2996} |
| `kind` | {'str': 2996} |
| `memoryTuning` | {'bool': 2996} |
| `memoryWatchPssKb` | {'int': 2996} |
| `picomPssKb` | {'int': 2996} |
| `playwrightServerPssKb` | {'int': 2996} |
| `playwrightWorkerPssKb` | {'int': 2996} |
| `sandHostPssKb` | {'int': 2996} |
| `sessionSyncPssKb` | {'int': 2996} |
| `storeFusePssKb` | {'int': 2996} |
| `supervisorPssKb` | {'int': 2996} |
| `systemdJournaldPssKb` | {'int': 2996} |
| `systemdOtherPssKb` | {'int': 2996} |
| `trustAnchorsPssKb` | {'int': 2996} |
| `uaGovernorPssKb` | {'int': 2996} |
| `unrecognizedNodeProcesses` | {'int': 2996} |
| `unrecognizedNodePssKb` | {'int': 2996} |
| `unrecognizedOtherPssKb` | {'int': 2996} |
| `webBotAuthPssKb` | {'int': 2996} |
| `websockifyPssKb` | {'int': 2996} |
| `windowRouterPssKb` | {'int': 2996} |
| `x11vncPssKb` | {'int': 2996} |
| `xfcePanelPssKb` | {'int': 2996} |
| `xfwm4PssKb` | {'int': 2996} |
| `xvfbPssKb` | {'int': 2996} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 600} |
| `kind` | {'str': 600} |
| `source` | {'str': 600} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2996 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
