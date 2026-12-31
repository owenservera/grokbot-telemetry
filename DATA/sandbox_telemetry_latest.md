# sandbox_telemetry_parse — 2026-12-31 23:34:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5353705 lines=7636
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3454 |
| `process_role_sample` | 3454 |
| `store_fuse_start` | 716 |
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
| `chromeBrowserPssKb` | {'int': 3454} |
| `chromeGpuPssKb` | {'int': 3454} |
| `chromeOtherPssKb` | {'int': 3454} |
| `chromeProcesses` | {'int': 3454} |
| `chromeProfiles` | {'int': 3454} |
| `chromeRendererMaxPssKb` | {'int': 3454} |
| `chromeRendererPssKb` | {'int': 3454} |
| `chromeRenderers` | {'int': 3454} |
| `chromeTabs` | {'int': 3454} |
| `chromeTabsProbedProfiles` | {'int': 3454} |
| `chromeUtilityPssKb` | {'int': 3454} |
| `desktopPssKb` | {'int': 3454} |
| `hostPssKb` | {'int': 3454} |
| `initMode` | {'str': 3454} |
| `kind` | {'str': 3454} |
| `memAvailableKb` | {'int': 3454} |
| `memTotalKb` | {'int': 3454} |
| `memoryTuning` | {'bool': 3454} |
| `otherPssKb` | {'int': 3454} |
| `processes` | {'int': 3454} |
| `pssFallbackProcesses` | {'int': 3454} |
| `pssShmemKb` | {'int': 3454} |
| `shmemKb` | {'int': 3454} |
| `systemdProcesses` | {'int': 3454} |
| `systemdPssKb` | {'int': 3454} |
| `tmpfsDevShmKb` | {'int': 3454} |
| `tmpfsOtherKb` | {'int': 3454} |
| `tmpfsRunKb` | {'int': 3454} |
| `tmpfsRunUserKb` | {'int': 3454} |
| `tmpfsTailnetKb` | {'int': 3454} |
| `tmpfsTotalUsedKb` | {'int': 3454} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3454} |
| `boundedLogPssKb` | {'int': 3454} |
| `boxNodeOtherPssKb` | {'int': 3454} |
| `boxSystemPssKb` | {'int': 3454} |
| `cookiePersistPssKb` | {'int': 3454} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3454} |
| `desktopOtherPssKb` | {'int': 3454} |
| `egressTunnelPssKb` | {'int': 3454} |
| `execDaemonPrimaryPssKb` | {'int': 3454} |
| `execDaemonWindowProcesses` | {'int': 3454} |
| `execDaemonWindowPssKb` | {'int': 3454} |
| `exitWatchPssKb` | {'int': 3454} |
| `kind` | {'str': 3454} |
| `memoryTuning` | {'bool': 3454} |
| `memoryWatchPssKb` | {'int': 3454} |
| `picomPssKb` | {'int': 3454} |
| `playwrightServerPssKb` | {'int': 3454} |
| `playwrightWorkerPssKb` | {'int': 3454} |
| `sandHostPssKb` | {'int': 3454} |
| `sessionSyncPssKb` | {'int': 3454} |
| `storeFusePssKb` | {'int': 3454} |
| `supervisorPssKb` | {'int': 3454} |
| `systemdJournaldPssKb` | {'int': 3454} |
| `systemdOtherPssKb` | {'int': 3454} |
| `trustAnchorsPssKb` | {'int': 3454} |
| `uaGovernorPssKb` | {'int': 3454} |
| `unrecognizedNodeProcesses` | {'int': 3454} |
| `unrecognizedNodePssKb` | {'int': 3454} |
| `unrecognizedOtherPssKb` | {'int': 3454} |
| `webBotAuthPssKb` | {'int': 3454} |
| `websockifyPssKb` | {'int': 3454} |
| `windowRouterPssKb` | {'int': 3454} |
| `x11vncPssKb` | {'int': 3454} |
| `xfcePanelPssKb` | {'int': 3454} |
| `xfwm4PssKb` | {'int': 3454} |
| `xvfbPssKb` | {'int': 3454} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 716} |
| `kind` | {'str': 716} |
| `source` | {'str': 716} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3454 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
