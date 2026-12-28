# sandbox_telemetry_parse — 2026-12-28 21:08:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=450306 lines=652
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 290 |
| `process_role_sample` | 290 |
| `store_fuse_start` | 64 |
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
| `chromeBrowserPssKb` | {'int': 290} |
| `chromeGpuPssKb` | {'int': 290} |
| `chromeOtherPssKb` | {'int': 290} |
| `chromeProcesses` | {'int': 290} |
| `chromeProfiles` | {'int': 290} |
| `chromeRendererMaxPssKb` | {'int': 290} |
| `chromeRendererPssKb` | {'int': 290} |
| `chromeRenderers` | {'int': 290} |
| `chromeTabs` | {'int': 290} |
| `chromeTabsProbedProfiles` | {'int': 290} |
| `chromeUtilityPssKb` | {'int': 290} |
| `desktopPssKb` | {'int': 290} |
| `hostPssKb` | {'int': 290} |
| `initMode` | {'str': 290} |
| `kind` | {'str': 290} |
| `memAvailableKb` | {'int': 290} |
| `memTotalKb` | {'int': 290} |
| `memoryTuning` | {'bool': 290} |
| `otherPssKb` | {'int': 290} |
| `processes` | {'int': 290} |
| `pssFallbackProcesses` | {'int': 290} |
| `pssShmemKb` | {'int': 290} |
| `shmemKb` | {'int': 290} |
| `systemdProcesses` | {'int': 290} |
| `systemdPssKb` | {'int': 290} |
| `tmpfsDevShmKb` | {'int': 290} |
| `tmpfsOtherKb` | {'int': 290} |
| `tmpfsRunKb` | {'int': 290} |
| `tmpfsRunUserKb` | {'int': 290} |
| `tmpfsTailnetKb` | {'int': 290} |
| `tmpfsTotalUsedKb` | {'int': 290} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 290} |
| `boundedLogPssKb` | {'int': 290} |
| `boxNodeOtherPssKb` | {'int': 290} |
| `boxSystemPssKb` | {'int': 290} |
| `cookiePersistPssKb` | {'int': 290} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 290} |
| `desktopOtherPssKb` | {'int': 290} |
| `egressTunnelPssKb` | {'int': 290} |
| `execDaemonPrimaryPssKb` | {'int': 290} |
| `execDaemonWindowProcesses` | {'int': 290} |
| `execDaemonWindowPssKb` | {'int': 290} |
| `exitWatchPssKb` | {'int': 290} |
| `kind` | {'str': 290} |
| `memoryTuning` | {'bool': 290} |
| `memoryWatchPssKb` | {'int': 290} |
| `picomPssKb` | {'int': 290} |
| `playwrightServerPssKb` | {'int': 290} |
| `playwrightWorkerPssKb` | {'int': 290} |
| `sandHostPssKb` | {'int': 290} |
| `sessionSyncPssKb` | {'int': 290} |
| `storeFusePssKb` | {'int': 290} |
| `supervisorPssKb` | {'int': 290} |
| `systemdJournaldPssKb` | {'int': 290} |
| `systemdOtherPssKb` | {'int': 290} |
| `trustAnchorsPssKb` | {'int': 290} |
| `uaGovernorPssKb` | {'int': 290} |
| `unrecognizedNodeProcesses` | {'int': 290} |
| `unrecognizedNodePssKb` | {'int': 290} |
| `unrecognizedOtherPssKb` | {'int': 290} |
| `webBotAuthPssKb` | {'int': 290} |
| `websockifyPssKb` | {'int': 290} |
| `windowRouterPssKb` | {'int': 290} |
| `x11vncPssKb` | {'int': 290} |
| `xfcePanelPssKb` | {'int': 290} |
| `xfwm4PssKb` | {'int': 290} |
| `xvfbPssKb` | {'int': 290} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 64} |
| `kind` | {'str': 64} |
| `source` | {'str': 64} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=290 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
