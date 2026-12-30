# sandbox_telemetry_parse — 2026-12-30 19:57:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3571144 lines=5075
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2305 |
| `process_role_sample` | 2305 |
| `store_fuse_start` | 457 |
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
| `chromeBrowserPssKb` | {'int': 2305} |
| `chromeGpuPssKb` | {'int': 2305} |
| `chromeOtherPssKb` | {'int': 2305} |
| `chromeProcesses` | {'int': 2305} |
| `chromeProfiles` | {'int': 2305} |
| `chromeRendererMaxPssKb` | {'int': 2305} |
| `chromeRendererPssKb` | {'int': 2305} |
| `chromeRenderers` | {'int': 2305} |
| `chromeTabs` | {'int': 2305} |
| `chromeTabsProbedProfiles` | {'int': 2305} |
| `chromeUtilityPssKb` | {'int': 2305} |
| `desktopPssKb` | {'int': 2305} |
| `hostPssKb` | {'int': 2305} |
| `initMode` | {'str': 2305} |
| `kind` | {'str': 2305} |
| `memAvailableKb` | {'int': 2305} |
| `memTotalKb` | {'int': 2305} |
| `memoryTuning` | {'bool': 2305} |
| `otherPssKb` | {'int': 2305} |
| `processes` | {'int': 2305} |
| `pssFallbackProcesses` | {'int': 2305} |
| `pssShmemKb` | {'int': 2305} |
| `shmemKb` | {'int': 2305} |
| `systemdProcesses` | {'int': 2305} |
| `systemdPssKb` | {'int': 2305} |
| `tmpfsDevShmKb` | {'int': 2305} |
| `tmpfsOtherKb` | {'int': 2305} |
| `tmpfsRunKb` | {'int': 2305} |
| `tmpfsRunUserKb` | {'int': 2305} |
| `tmpfsTailnetKb` | {'int': 2305} |
| `tmpfsTotalUsedKb` | {'int': 2305} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2305} |
| `boundedLogPssKb` | {'int': 2305} |
| `boxNodeOtherPssKb` | {'int': 2305} |
| `boxSystemPssKb` | {'int': 2305} |
| `cookiePersistPssKb` | {'int': 2305} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2305} |
| `desktopOtherPssKb` | {'int': 2305} |
| `egressTunnelPssKb` | {'int': 2305} |
| `execDaemonPrimaryPssKb` | {'int': 2305} |
| `execDaemonWindowProcesses` | {'int': 2305} |
| `execDaemonWindowPssKb` | {'int': 2305} |
| `exitWatchPssKb` | {'int': 2305} |
| `kind` | {'str': 2305} |
| `memoryTuning` | {'bool': 2305} |
| `memoryWatchPssKb` | {'int': 2305} |
| `picomPssKb` | {'int': 2305} |
| `playwrightServerPssKb` | {'int': 2305} |
| `playwrightWorkerPssKb` | {'int': 2305} |
| `sandHostPssKb` | {'int': 2305} |
| `sessionSyncPssKb` | {'int': 2305} |
| `storeFusePssKb` | {'int': 2305} |
| `supervisorPssKb` | {'int': 2305} |
| `systemdJournaldPssKb` | {'int': 2305} |
| `systemdOtherPssKb` | {'int': 2305} |
| `trustAnchorsPssKb` | {'int': 2305} |
| `uaGovernorPssKb` | {'int': 2305} |
| `unrecognizedNodeProcesses` | {'int': 2305} |
| `unrecognizedNodePssKb` | {'int': 2305} |
| `unrecognizedOtherPssKb` | {'int': 2305} |
| `webBotAuthPssKb` | {'int': 2305} |
| `websockifyPssKb` | {'int': 2305} |
| `windowRouterPssKb` | {'int': 2305} |
| `x11vncPssKb` | {'int': 2305} |
| `xfcePanelPssKb` | {'int': 2305} |
| `xfwm4PssKb` | {'int': 2305} |
| `xvfbPssKb` | {'int': 2305} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 457} |
| `kind` | {'str': 457} |
| `source` | {'str': 457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2305 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
