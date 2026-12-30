# sandbox_telemetry_parse — 2026-12-30 19:37:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3547926 lines=5042
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2290 |
| `process_role_sample` | 2290 |
| `store_fuse_start` | 454 |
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
| `chromeBrowserPssKb` | {'int': 2290} |
| `chromeGpuPssKb` | {'int': 2290} |
| `chromeOtherPssKb` | {'int': 2290} |
| `chromeProcesses` | {'int': 2290} |
| `chromeProfiles` | {'int': 2290} |
| `chromeRendererMaxPssKb` | {'int': 2290} |
| `chromeRendererPssKb` | {'int': 2290} |
| `chromeRenderers` | {'int': 2290} |
| `chromeTabs` | {'int': 2290} |
| `chromeTabsProbedProfiles` | {'int': 2290} |
| `chromeUtilityPssKb` | {'int': 2290} |
| `desktopPssKb` | {'int': 2290} |
| `hostPssKb` | {'int': 2290} |
| `initMode` | {'str': 2290} |
| `kind` | {'str': 2290} |
| `memAvailableKb` | {'int': 2290} |
| `memTotalKb` | {'int': 2290} |
| `memoryTuning` | {'bool': 2290} |
| `otherPssKb` | {'int': 2290} |
| `processes` | {'int': 2290} |
| `pssFallbackProcesses` | {'int': 2290} |
| `pssShmemKb` | {'int': 2290} |
| `shmemKb` | {'int': 2290} |
| `systemdProcesses` | {'int': 2290} |
| `systemdPssKb` | {'int': 2290} |
| `tmpfsDevShmKb` | {'int': 2290} |
| `tmpfsOtherKb` | {'int': 2290} |
| `tmpfsRunKb` | {'int': 2290} |
| `tmpfsRunUserKb` | {'int': 2290} |
| `tmpfsTailnetKb` | {'int': 2290} |
| `tmpfsTotalUsedKb` | {'int': 2290} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2290} |
| `boundedLogPssKb` | {'int': 2290} |
| `boxNodeOtherPssKb` | {'int': 2290} |
| `boxSystemPssKb` | {'int': 2290} |
| `cookiePersistPssKb` | {'int': 2290} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2290} |
| `desktopOtherPssKb` | {'int': 2290} |
| `egressTunnelPssKb` | {'int': 2290} |
| `execDaemonPrimaryPssKb` | {'int': 2290} |
| `execDaemonWindowProcesses` | {'int': 2290} |
| `execDaemonWindowPssKb` | {'int': 2290} |
| `exitWatchPssKb` | {'int': 2290} |
| `kind` | {'str': 2290} |
| `memoryTuning` | {'bool': 2290} |
| `memoryWatchPssKb` | {'int': 2290} |
| `picomPssKb` | {'int': 2290} |
| `playwrightServerPssKb` | {'int': 2290} |
| `playwrightWorkerPssKb` | {'int': 2290} |
| `sandHostPssKb` | {'int': 2290} |
| `sessionSyncPssKb` | {'int': 2290} |
| `storeFusePssKb` | {'int': 2290} |
| `supervisorPssKb` | {'int': 2290} |
| `systemdJournaldPssKb` | {'int': 2290} |
| `systemdOtherPssKb` | {'int': 2290} |
| `trustAnchorsPssKb` | {'int': 2290} |
| `uaGovernorPssKb` | {'int': 2290} |
| `unrecognizedNodeProcesses` | {'int': 2290} |
| `unrecognizedNodePssKb` | {'int': 2290} |
| `unrecognizedOtherPssKb` | {'int': 2290} |
| `webBotAuthPssKb` | {'int': 2290} |
| `websockifyPssKb` | {'int': 2290} |
| `windowRouterPssKb` | {'int': 2290} |
| `x11vncPssKb` | {'int': 2290} |
| `xfcePanelPssKb` | {'int': 2290} |
| `xfwm4PssKb` | {'int': 2290} |
| `xvfbPssKb` | {'int': 2290} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 454} |
| `kind` | {'str': 454} |
| `source` | {'str': 454} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2290 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
