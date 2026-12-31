# sandbox_telemetry_parse — 2026-12-31 04:00:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4095680 lines=5830
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2643 |
| `process_role_sample` | 2643 |
| `store_fuse_start` | 532 |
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
| `chromeBrowserPssKb` | {'int': 2643} |
| `chromeGpuPssKb` | {'int': 2643} |
| `chromeOtherPssKb` | {'int': 2643} |
| `chromeProcesses` | {'int': 2643} |
| `chromeProfiles` | {'int': 2643} |
| `chromeRendererMaxPssKb` | {'int': 2643} |
| `chromeRendererPssKb` | {'int': 2643} |
| `chromeRenderers` | {'int': 2643} |
| `chromeTabs` | {'int': 2643} |
| `chromeTabsProbedProfiles` | {'int': 2643} |
| `chromeUtilityPssKb` | {'int': 2643} |
| `desktopPssKb` | {'int': 2643} |
| `hostPssKb` | {'int': 2643} |
| `initMode` | {'str': 2643} |
| `kind` | {'str': 2643} |
| `memAvailableKb` | {'int': 2643} |
| `memTotalKb` | {'int': 2643} |
| `memoryTuning` | {'bool': 2643} |
| `otherPssKb` | {'int': 2643} |
| `processes` | {'int': 2643} |
| `pssFallbackProcesses` | {'int': 2643} |
| `pssShmemKb` | {'int': 2643} |
| `shmemKb` | {'int': 2643} |
| `systemdProcesses` | {'int': 2643} |
| `systemdPssKb` | {'int': 2643} |
| `tmpfsDevShmKb` | {'int': 2643} |
| `tmpfsOtherKb` | {'int': 2643} |
| `tmpfsRunKb` | {'int': 2643} |
| `tmpfsRunUserKb` | {'int': 2643} |
| `tmpfsTailnetKb` | {'int': 2643} |
| `tmpfsTotalUsedKb` | {'int': 2643} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2643} |
| `boundedLogPssKb` | {'int': 2643} |
| `boxNodeOtherPssKb` | {'int': 2643} |
| `boxSystemPssKb` | {'int': 2643} |
| `cookiePersistPssKb` | {'int': 2643} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2643} |
| `desktopOtherPssKb` | {'int': 2643} |
| `egressTunnelPssKb` | {'int': 2643} |
| `execDaemonPrimaryPssKb` | {'int': 2643} |
| `execDaemonWindowProcesses` | {'int': 2643} |
| `execDaemonWindowPssKb` | {'int': 2643} |
| `exitWatchPssKb` | {'int': 2643} |
| `kind` | {'str': 2643} |
| `memoryTuning` | {'bool': 2643} |
| `memoryWatchPssKb` | {'int': 2643} |
| `picomPssKb` | {'int': 2643} |
| `playwrightServerPssKb` | {'int': 2643} |
| `playwrightWorkerPssKb` | {'int': 2643} |
| `sandHostPssKb` | {'int': 2643} |
| `sessionSyncPssKb` | {'int': 2643} |
| `storeFusePssKb` | {'int': 2643} |
| `supervisorPssKb` | {'int': 2643} |
| `systemdJournaldPssKb` | {'int': 2643} |
| `systemdOtherPssKb` | {'int': 2643} |
| `trustAnchorsPssKb` | {'int': 2643} |
| `uaGovernorPssKb` | {'int': 2643} |
| `unrecognizedNodeProcesses` | {'int': 2643} |
| `unrecognizedNodePssKb` | {'int': 2643} |
| `unrecognizedOtherPssKb` | {'int': 2643} |
| `webBotAuthPssKb` | {'int': 2643} |
| `websockifyPssKb` | {'int': 2643} |
| `windowRouterPssKb` | {'int': 2643} |
| `x11vncPssKb` | {'int': 2643} |
| `xfcePanelPssKb` | {'int': 2643} |
| `xfwm4PssKb` | {'int': 2643} |
| `xvfbPssKb` | {'int': 2643} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 532} |
| `kind` | {'str': 532} |
| `source` | {'str': 532} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2643 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
