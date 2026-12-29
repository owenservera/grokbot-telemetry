# sandbox_telemetry_parse — 2026-12-30 00:30:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2288407 lines=3253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1477 |
| `process_role_sample` | 1477 |
| `store_fuse_start` | 291 |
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
| `chromeBrowserPssKb` | {'int': 1477} |
| `chromeGpuPssKb` | {'int': 1477} |
| `chromeOtherPssKb` | {'int': 1477} |
| `chromeProcesses` | {'int': 1477} |
| `chromeProfiles` | {'int': 1477} |
| `chromeRendererMaxPssKb` | {'int': 1477} |
| `chromeRendererPssKb` | {'int': 1477} |
| `chromeRenderers` | {'int': 1477} |
| `chromeTabs` | {'int': 1477} |
| `chromeTabsProbedProfiles` | {'int': 1477} |
| `chromeUtilityPssKb` | {'int': 1477} |
| `desktopPssKb` | {'int': 1477} |
| `hostPssKb` | {'int': 1477} |
| `initMode` | {'str': 1477} |
| `kind` | {'str': 1477} |
| `memAvailableKb` | {'int': 1477} |
| `memTotalKb` | {'int': 1477} |
| `memoryTuning` | {'bool': 1477} |
| `otherPssKb` | {'int': 1477} |
| `processes` | {'int': 1477} |
| `pssFallbackProcesses` | {'int': 1477} |
| `pssShmemKb` | {'int': 1477} |
| `shmemKb` | {'int': 1477} |
| `systemdProcesses` | {'int': 1477} |
| `systemdPssKb` | {'int': 1477} |
| `tmpfsDevShmKb` | {'int': 1477} |
| `tmpfsOtherKb` | {'int': 1477} |
| `tmpfsRunKb` | {'int': 1477} |
| `tmpfsRunUserKb` | {'int': 1477} |
| `tmpfsTailnetKb` | {'int': 1477} |
| `tmpfsTotalUsedKb` | {'int': 1477} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1477} |
| `boundedLogPssKb` | {'int': 1477} |
| `boxNodeOtherPssKb` | {'int': 1477} |
| `boxSystemPssKb` | {'int': 1477} |
| `cookiePersistPssKb` | {'int': 1477} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1477} |
| `desktopOtherPssKb` | {'int': 1477} |
| `egressTunnelPssKb` | {'int': 1477} |
| `execDaemonPrimaryPssKb` | {'int': 1477} |
| `execDaemonWindowProcesses` | {'int': 1477} |
| `execDaemonWindowPssKb` | {'int': 1477} |
| `exitWatchPssKb` | {'int': 1477} |
| `kind` | {'str': 1477} |
| `memoryTuning` | {'bool': 1477} |
| `memoryWatchPssKb` | {'int': 1477} |
| `picomPssKb` | {'int': 1477} |
| `playwrightServerPssKb` | {'int': 1477} |
| `playwrightWorkerPssKb` | {'int': 1477} |
| `sandHostPssKb` | {'int': 1477} |
| `sessionSyncPssKb` | {'int': 1477} |
| `storeFusePssKb` | {'int': 1477} |
| `supervisorPssKb` | {'int': 1477} |
| `systemdJournaldPssKb` | {'int': 1477} |
| `systemdOtherPssKb` | {'int': 1477} |
| `trustAnchorsPssKb` | {'int': 1477} |
| `uaGovernorPssKb` | {'int': 1477} |
| `unrecognizedNodeProcesses` | {'int': 1477} |
| `unrecognizedNodePssKb` | {'int': 1477} |
| `unrecognizedOtherPssKb` | {'int': 1477} |
| `webBotAuthPssKb` | {'int': 1477} |
| `websockifyPssKb` | {'int': 1477} |
| `windowRouterPssKb` | {'int': 1477} |
| `x11vncPssKb` | {'int': 1477} |
| `xfcePanelPssKb` | {'int': 1477} |
| `xfwm4PssKb` | {'int': 1477} |
| `xvfbPssKb` | {'int': 1477} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 291} |
| `kind` | {'str': 291} |
| `source` | {'str': 291} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1477 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
