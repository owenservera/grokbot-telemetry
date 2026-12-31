# sandbox_telemetry_parse — 2026-12-31 05:43:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4214826 lines=5997
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2720 |
| `process_role_sample` | 2720 |
| `store_fuse_start` | 545 |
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
| `chromeBrowserPssKb` | {'int': 2720} |
| `chromeGpuPssKb` | {'int': 2720} |
| `chromeOtherPssKb` | {'int': 2720} |
| `chromeProcesses` | {'int': 2720} |
| `chromeProfiles` | {'int': 2720} |
| `chromeRendererMaxPssKb` | {'int': 2720} |
| `chromeRendererPssKb` | {'int': 2720} |
| `chromeRenderers` | {'int': 2720} |
| `chromeTabs` | {'int': 2720} |
| `chromeTabsProbedProfiles` | {'int': 2720} |
| `chromeUtilityPssKb` | {'int': 2720} |
| `desktopPssKb` | {'int': 2720} |
| `hostPssKb` | {'int': 2720} |
| `initMode` | {'str': 2720} |
| `kind` | {'str': 2720} |
| `memAvailableKb` | {'int': 2720} |
| `memTotalKb` | {'int': 2720} |
| `memoryTuning` | {'bool': 2720} |
| `otherPssKb` | {'int': 2720} |
| `processes` | {'int': 2720} |
| `pssFallbackProcesses` | {'int': 2720} |
| `pssShmemKb` | {'int': 2720} |
| `shmemKb` | {'int': 2720} |
| `systemdProcesses` | {'int': 2720} |
| `systemdPssKb` | {'int': 2720} |
| `tmpfsDevShmKb` | {'int': 2720} |
| `tmpfsOtherKb` | {'int': 2720} |
| `tmpfsRunKb` | {'int': 2720} |
| `tmpfsRunUserKb` | {'int': 2720} |
| `tmpfsTailnetKb` | {'int': 2720} |
| `tmpfsTotalUsedKb` | {'int': 2720} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2720} |
| `boundedLogPssKb` | {'int': 2720} |
| `boxNodeOtherPssKb` | {'int': 2720} |
| `boxSystemPssKb` | {'int': 2720} |
| `cookiePersistPssKb` | {'int': 2720} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2720} |
| `desktopOtherPssKb` | {'int': 2720} |
| `egressTunnelPssKb` | {'int': 2720} |
| `execDaemonPrimaryPssKb` | {'int': 2720} |
| `execDaemonWindowProcesses` | {'int': 2720} |
| `execDaemonWindowPssKb` | {'int': 2720} |
| `exitWatchPssKb` | {'int': 2720} |
| `kind` | {'str': 2720} |
| `memoryTuning` | {'bool': 2720} |
| `memoryWatchPssKb` | {'int': 2720} |
| `picomPssKb` | {'int': 2720} |
| `playwrightServerPssKb` | {'int': 2720} |
| `playwrightWorkerPssKb` | {'int': 2720} |
| `sandHostPssKb` | {'int': 2720} |
| `sessionSyncPssKb` | {'int': 2720} |
| `storeFusePssKb` | {'int': 2720} |
| `supervisorPssKb` | {'int': 2720} |
| `systemdJournaldPssKb` | {'int': 2720} |
| `systemdOtherPssKb` | {'int': 2720} |
| `trustAnchorsPssKb` | {'int': 2720} |
| `uaGovernorPssKb` | {'int': 2720} |
| `unrecognizedNodeProcesses` | {'int': 2720} |
| `unrecognizedNodePssKb` | {'int': 2720} |
| `unrecognizedOtherPssKb` | {'int': 2720} |
| `webBotAuthPssKb` | {'int': 2720} |
| `websockifyPssKb` | {'int': 2720} |
| `windowRouterPssKb` | {'int': 2720} |
| `x11vncPssKb` | {'int': 2720} |
| `xfcePanelPssKb` | {'int': 2720} |
| `xfwm4PssKb` | {'int': 2720} |
| `xvfbPssKb` | {'int': 2720} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 545} |
| `kind` | {'str': 545} |
| `source` | {'str': 545} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2720 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
