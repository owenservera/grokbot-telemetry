# sandbox_telemetry_parse — 2026-12-29 14:04:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1585768 lines=2263
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1023 |
| `process_role_sample` | 1023 |
| `store_fuse_start` | 209 |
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
| `chromeBrowserPssKb` | {'int': 1023} |
| `chromeGpuPssKb` | {'int': 1023} |
| `chromeOtherPssKb` | {'int': 1023} |
| `chromeProcesses` | {'int': 1023} |
| `chromeProfiles` | {'int': 1023} |
| `chromeRendererMaxPssKb` | {'int': 1023} |
| `chromeRendererPssKb` | {'int': 1023} |
| `chromeRenderers` | {'int': 1023} |
| `chromeTabs` | {'int': 1023} |
| `chromeTabsProbedProfiles` | {'int': 1023} |
| `chromeUtilityPssKb` | {'int': 1023} |
| `desktopPssKb` | {'int': 1023} |
| `hostPssKb` | {'int': 1023} |
| `initMode` | {'str': 1023} |
| `kind` | {'str': 1023} |
| `memAvailableKb` | {'int': 1023} |
| `memTotalKb` | {'int': 1023} |
| `memoryTuning` | {'bool': 1023} |
| `otherPssKb` | {'int': 1023} |
| `processes` | {'int': 1023} |
| `pssFallbackProcesses` | {'int': 1023} |
| `pssShmemKb` | {'int': 1023} |
| `shmemKb` | {'int': 1023} |
| `systemdProcesses` | {'int': 1023} |
| `systemdPssKb` | {'int': 1023} |
| `tmpfsDevShmKb` | {'int': 1023} |
| `tmpfsOtherKb` | {'int': 1023} |
| `tmpfsRunKb` | {'int': 1023} |
| `tmpfsRunUserKb` | {'int': 1023} |
| `tmpfsTailnetKb` | {'int': 1023} |
| `tmpfsTotalUsedKb` | {'int': 1023} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1023} |
| `boundedLogPssKb` | {'int': 1023} |
| `boxNodeOtherPssKb` | {'int': 1023} |
| `boxSystemPssKb` | {'int': 1023} |
| `cookiePersistPssKb` | {'int': 1023} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1023} |
| `desktopOtherPssKb` | {'int': 1023} |
| `egressTunnelPssKb` | {'int': 1023} |
| `execDaemonPrimaryPssKb` | {'int': 1023} |
| `execDaemonWindowProcesses` | {'int': 1023} |
| `execDaemonWindowPssKb` | {'int': 1023} |
| `exitWatchPssKb` | {'int': 1023} |
| `kind` | {'str': 1023} |
| `memoryTuning` | {'bool': 1023} |
| `memoryWatchPssKb` | {'int': 1023} |
| `picomPssKb` | {'int': 1023} |
| `playwrightServerPssKb` | {'int': 1023} |
| `playwrightWorkerPssKb` | {'int': 1023} |
| `sandHostPssKb` | {'int': 1023} |
| `sessionSyncPssKb` | {'int': 1023} |
| `storeFusePssKb` | {'int': 1023} |
| `supervisorPssKb` | {'int': 1023} |
| `systemdJournaldPssKb` | {'int': 1023} |
| `systemdOtherPssKb` | {'int': 1023} |
| `trustAnchorsPssKb` | {'int': 1023} |
| `uaGovernorPssKb` | {'int': 1023} |
| `unrecognizedNodeProcesses` | {'int': 1023} |
| `unrecognizedNodePssKb` | {'int': 1023} |
| `unrecognizedOtherPssKb` | {'int': 1023} |
| `webBotAuthPssKb` | {'int': 1023} |
| `websockifyPssKb` | {'int': 1023} |
| `windowRouterPssKb` | {'int': 1023} |
| `x11vncPssKb` | {'int': 1023} |
| `xfcePanelPssKb` | {'int': 1023} |
| `xfwm4PssKb` | {'int': 1023} |
| `xvfbPssKb` | {'int': 1023} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 209} |
| `kind` | {'str': 209} |
| `source` | {'str': 209} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1023 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
