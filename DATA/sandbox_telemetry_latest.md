# sandbox_telemetry_parse — 2026-12-31 20:05:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5122894 lines=7308
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3305 |
| `process_role_sample` | 3305 |
| `store_fuse_start` | 686 |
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
| `chromeBrowserPssKb` | {'int': 3305} |
| `chromeGpuPssKb` | {'int': 3305} |
| `chromeOtherPssKb` | {'int': 3305} |
| `chromeProcesses` | {'int': 3305} |
| `chromeProfiles` | {'int': 3305} |
| `chromeRendererMaxPssKb` | {'int': 3305} |
| `chromeRendererPssKb` | {'int': 3305} |
| `chromeRenderers` | {'int': 3305} |
| `chromeTabs` | {'int': 3305} |
| `chromeTabsProbedProfiles` | {'int': 3305} |
| `chromeUtilityPssKb` | {'int': 3305} |
| `desktopPssKb` | {'int': 3305} |
| `hostPssKb` | {'int': 3305} |
| `initMode` | {'str': 3305} |
| `kind` | {'str': 3305} |
| `memAvailableKb` | {'int': 3305} |
| `memTotalKb` | {'int': 3305} |
| `memoryTuning` | {'bool': 3305} |
| `otherPssKb` | {'int': 3305} |
| `processes` | {'int': 3305} |
| `pssFallbackProcesses` | {'int': 3305} |
| `pssShmemKb` | {'int': 3305} |
| `shmemKb` | {'int': 3305} |
| `systemdProcesses` | {'int': 3305} |
| `systemdPssKb` | {'int': 3305} |
| `tmpfsDevShmKb` | {'int': 3305} |
| `tmpfsOtherKb` | {'int': 3305} |
| `tmpfsRunKb` | {'int': 3305} |
| `tmpfsRunUserKb` | {'int': 3305} |
| `tmpfsTailnetKb` | {'int': 3305} |
| `tmpfsTotalUsedKb` | {'int': 3305} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3305} |
| `boundedLogPssKb` | {'int': 3305} |
| `boxNodeOtherPssKb` | {'int': 3305} |
| `boxSystemPssKb` | {'int': 3305} |
| `cookiePersistPssKb` | {'int': 3305} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3305} |
| `desktopOtherPssKb` | {'int': 3305} |
| `egressTunnelPssKb` | {'int': 3305} |
| `execDaemonPrimaryPssKb` | {'int': 3305} |
| `execDaemonWindowProcesses` | {'int': 3305} |
| `execDaemonWindowPssKb` | {'int': 3305} |
| `exitWatchPssKb` | {'int': 3305} |
| `kind` | {'str': 3305} |
| `memoryTuning` | {'bool': 3305} |
| `memoryWatchPssKb` | {'int': 3305} |
| `picomPssKb` | {'int': 3305} |
| `playwrightServerPssKb` | {'int': 3305} |
| `playwrightWorkerPssKb` | {'int': 3305} |
| `sandHostPssKb` | {'int': 3305} |
| `sessionSyncPssKb` | {'int': 3305} |
| `storeFusePssKb` | {'int': 3305} |
| `supervisorPssKb` | {'int': 3305} |
| `systemdJournaldPssKb` | {'int': 3305} |
| `systemdOtherPssKb` | {'int': 3305} |
| `trustAnchorsPssKb` | {'int': 3305} |
| `uaGovernorPssKb` | {'int': 3305} |
| `unrecognizedNodeProcesses` | {'int': 3305} |
| `unrecognizedNodePssKb` | {'int': 3305} |
| `unrecognizedOtherPssKb` | {'int': 3305} |
| `webBotAuthPssKb` | {'int': 3305} |
| `websockifyPssKb` | {'int': 3305} |
| `windowRouterPssKb` | {'int': 3305} |
| `x11vncPssKb` | {'int': 3305} |
| `xfcePanelPssKb` | {'int': 3305} |
| `xfwm4PssKb` | {'int': 3305} |
| `xvfbPssKb` | {'int': 3305} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 686} |
| `kind` | {'str': 686} |
| `source` | {'str': 686} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3305 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
