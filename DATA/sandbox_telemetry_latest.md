# sandbox_telemetry_parse — 2026-12-31 02:25:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3996321 lines=5686
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2579 |
| `process_role_sample` | 2579 |
| `store_fuse_start` | 516 |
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
| `chromeBrowserPssKb` | {'int': 2579} |
| `chromeGpuPssKb` | {'int': 2579} |
| `chromeOtherPssKb` | {'int': 2579} |
| `chromeProcesses` | {'int': 2579} |
| `chromeProfiles` | {'int': 2579} |
| `chromeRendererMaxPssKb` | {'int': 2579} |
| `chromeRendererPssKb` | {'int': 2579} |
| `chromeRenderers` | {'int': 2579} |
| `chromeTabs` | {'int': 2579} |
| `chromeTabsProbedProfiles` | {'int': 2579} |
| `chromeUtilityPssKb` | {'int': 2579} |
| `desktopPssKb` | {'int': 2579} |
| `hostPssKb` | {'int': 2579} |
| `initMode` | {'str': 2579} |
| `kind` | {'str': 2579} |
| `memAvailableKb` | {'int': 2579} |
| `memTotalKb` | {'int': 2579} |
| `memoryTuning` | {'bool': 2579} |
| `otherPssKb` | {'int': 2579} |
| `processes` | {'int': 2579} |
| `pssFallbackProcesses` | {'int': 2579} |
| `pssShmemKb` | {'int': 2579} |
| `shmemKb` | {'int': 2579} |
| `systemdProcesses` | {'int': 2579} |
| `systemdPssKb` | {'int': 2579} |
| `tmpfsDevShmKb` | {'int': 2579} |
| `tmpfsOtherKb` | {'int': 2579} |
| `tmpfsRunKb` | {'int': 2579} |
| `tmpfsRunUserKb` | {'int': 2579} |
| `tmpfsTailnetKb` | {'int': 2579} |
| `tmpfsTotalUsedKb` | {'int': 2579} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2579} |
| `boundedLogPssKb` | {'int': 2579} |
| `boxNodeOtherPssKb` | {'int': 2579} |
| `boxSystemPssKb` | {'int': 2579} |
| `cookiePersistPssKb` | {'int': 2579} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2579} |
| `desktopOtherPssKb` | {'int': 2579} |
| `egressTunnelPssKb` | {'int': 2579} |
| `execDaemonPrimaryPssKb` | {'int': 2579} |
| `execDaemonWindowProcesses` | {'int': 2579} |
| `execDaemonWindowPssKb` | {'int': 2579} |
| `exitWatchPssKb` | {'int': 2579} |
| `kind` | {'str': 2579} |
| `memoryTuning` | {'bool': 2579} |
| `memoryWatchPssKb` | {'int': 2579} |
| `picomPssKb` | {'int': 2579} |
| `playwrightServerPssKb` | {'int': 2579} |
| `playwrightWorkerPssKb` | {'int': 2579} |
| `sandHostPssKb` | {'int': 2579} |
| `sessionSyncPssKb` | {'int': 2579} |
| `storeFusePssKb` | {'int': 2579} |
| `supervisorPssKb` | {'int': 2579} |
| `systemdJournaldPssKb` | {'int': 2579} |
| `systemdOtherPssKb` | {'int': 2579} |
| `trustAnchorsPssKb` | {'int': 2579} |
| `uaGovernorPssKb` | {'int': 2579} |
| `unrecognizedNodeProcesses` | {'int': 2579} |
| `unrecognizedNodePssKb` | {'int': 2579} |
| `unrecognizedOtherPssKb` | {'int': 2579} |
| `webBotAuthPssKb` | {'int': 2579} |
| `websockifyPssKb` | {'int': 2579} |
| `windowRouterPssKb` | {'int': 2579} |
| `x11vncPssKb` | {'int': 2579} |
| `xfcePanelPssKb` | {'int': 2579} |
| `xfwm4PssKb` | {'int': 2579} |
| `xvfbPssKb` | {'int': 2579} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 516} |
| `kind` | {'str': 516} |
| `source` | {'str': 516} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2579 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
