# sandbox_telemetry_parse — 2026-12-28 18:43:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=298226 lines=433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 192 |
| `process_role_sample` | 192 |
| `store_fuse_start` | 41 |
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
| `chromeBrowserPssKb` | {'int': 192} |
| `chromeGpuPssKb` | {'int': 192} |
| `chromeOtherPssKb` | {'int': 192} |
| `chromeProcesses` | {'int': 192} |
| `chromeProfiles` | {'int': 192} |
| `chromeRendererMaxPssKb` | {'int': 192} |
| `chromeRendererPssKb` | {'int': 192} |
| `chromeRenderers` | {'int': 192} |
| `chromeTabs` | {'int': 192} |
| `chromeTabsProbedProfiles` | {'int': 192} |
| `chromeUtilityPssKb` | {'int': 192} |
| `desktopPssKb` | {'int': 192} |
| `hostPssKb` | {'int': 192} |
| `initMode` | {'str': 192} |
| `kind` | {'str': 192} |
| `memAvailableKb` | {'int': 192} |
| `memTotalKb` | {'int': 192} |
| `memoryTuning` | {'bool': 192} |
| `otherPssKb` | {'int': 192} |
| `processes` | {'int': 192} |
| `pssFallbackProcesses` | {'int': 192} |
| `pssShmemKb` | {'int': 192} |
| `shmemKb` | {'int': 192} |
| `systemdProcesses` | {'int': 192} |
| `systemdPssKb` | {'int': 192} |
| `tmpfsDevShmKb` | {'int': 192} |
| `tmpfsOtherKb` | {'int': 192} |
| `tmpfsRunKb` | {'int': 192} |
| `tmpfsRunUserKb` | {'int': 192} |
| `tmpfsTailnetKb` | {'int': 192} |
| `tmpfsTotalUsedKb` | {'int': 192} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 192} |
| `boundedLogPssKb` | {'int': 192} |
| `boxNodeOtherPssKb` | {'int': 192} |
| `boxSystemPssKb` | {'int': 192} |
| `cookiePersistPssKb` | {'int': 192} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 192} |
| `desktopOtherPssKb` | {'int': 192} |
| `egressTunnelPssKb` | {'int': 192} |
| `execDaemonPrimaryPssKb` | {'int': 192} |
| `execDaemonWindowProcesses` | {'int': 192} |
| `execDaemonWindowPssKb` | {'int': 192} |
| `exitWatchPssKb` | {'int': 192} |
| `kind` | {'str': 192} |
| `memoryTuning` | {'bool': 192} |
| `memoryWatchPssKb` | {'int': 192} |
| `picomPssKb` | {'int': 192} |
| `playwrightServerPssKb` | {'int': 192} |
| `playwrightWorkerPssKb` | {'int': 192} |
| `sandHostPssKb` | {'int': 192} |
| `sessionSyncPssKb` | {'int': 192} |
| `storeFusePssKb` | {'int': 192} |
| `supervisorPssKb` | {'int': 192} |
| `systemdJournaldPssKb` | {'int': 192} |
| `systemdOtherPssKb` | {'int': 192} |
| `trustAnchorsPssKb` | {'int': 192} |
| `uaGovernorPssKb` | {'int': 192} |
| `unrecognizedNodeProcesses` | {'int': 192} |
| `unrecognizedNodePssKb` | {'int': 192} |
| `unrecognizedOtherPssKb` | {'int': 192} |
| `webBotAuthPssKb` | {'int': 192} |
| `websockifyPssKb` | {'int': 192} |
| `windowRouterPssKb` | {'int': 192} |
| `x11vncPssKb` | {'int': 192} |
| `xfcePanelPssKb` | {'int': 192} |
| `xfwm4PssKb` | {'int': 192} |
| `xvfbPssKb` | {'int': 192} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 41} |
| `kind` | {'str': 41} |
| `source` | {'str': 41} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=192 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
