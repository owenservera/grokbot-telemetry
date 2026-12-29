# sandbox_telemetry_parse — 2026-12-29 21:39:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2110119 lines=2998
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1362 |
| `process_role_sample` | 1362 |
| `store_fuse_start` | 266 |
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
| `chromeBrowserPssKb` | {'int': 1362} |
| `chromeGpuPssKb` | {'int': 1362} |
| `chromeOtherPssKb` | {'int': 1362} |
| `chromeProcesses` | {'int': 1362} |
| `chromeProfiles` | {'int': 1362} |
| `chromeRendererMaxPssKb` | {'int': 1362} |
| `chromeRendererPssKb` | {'int': 1362} |
| `chromeRenderers` | {'int': 1362} |
| `chromeTabs` | {'int': 1362} |
| `chromeTabsProbedProfiles` | {'int': 1362} |
| `chromeUtilityPssKb` | {'int': 1362} |
| `desktopPssKb` | {'int': 1362} |
| `hostPssKb` | {'int': 1362} |
| `initMode` | {'str': 1362} |
| `kind` | {'str': 1362} |
| `memAvailableKb` | {'int': 1362} |
| `memTotalKb` | {'int': 1362} |
| `memoryTuning` | {'bool': 1362} |
| `otherPssKb` | {'int': 1362} |
| `processes` | {'int': 1362} |
| `pssFallbackProcesses` | {'int': 1362} |
| `pssShmemKb` | {'int': 1362} |
| `shmemKb` | {'int': 1362} |
| `systemdProcesses` | {'int': 1362} |
| `systemdPssKb` | {'int': 1362} |
| `tmpfsDevShmKb` | {'int': 1362} |
| `tmpfsOtherKb` | {'int': 1362} |
| `tmpfsRunKb` | {'int': 1362} |
| `tmpfsRunUserKb` | {'int': 1362} |
| `tmpfsTailnetKb` | {'int': 1362} |
| `tmpfsTotalUsedKb` | {'int': 1362} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1362} |
| `boundedLogPssKb` | {'int': 1362} |
| `boxNodeOtherPssKb` | {'int': 1362} |
| `boxSystemPssKb` | {'int': 1362} |
| `cookiePersistPssKb` | {'int': 1362} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1362} |
| `desktopOtherPssKb` | {'int': 1362} |
| `egressTunnelPssKb` | {'int': 1362} |
| `execDaemonPrimaryPssKb` | {'int': 1362} |
| `execDaemonWindowProcesses` | {'int': 1362} |
| `execDaemonWindowPssKb` | {'int': 1362} |
| `exitWatchPssKb` | {'int': 1362} |
| `kind` | {'str': 1362} |
| `memoryTuning` | {'bool': 1362} |
| `memoryWatchPssKb` | {'int': 1362} |
| `picomPssKb` | {'int': 1362} |
| `playwrightServerPssKb` | {'int': 1362} |
| `playwrightWorkerPssKb` | {'int': 1362} |
| `sandHostPssKb` | {'int': 1362} |
| `sessionSyncPssKb` | {'int': 1362} |
| `storeFusePssKb` | {'int': 1362} |
| `supervisorPssKb` | {'int': 1362} |
| `systemdJournaldPssKb` | {'int': 1362} |
| `systemdOtherPssKb` | {'int': 1362} |
| `trustAnchorsPssKb` | {'int': 1362} |
| `uaGovernorPssKb` | {'int': 1362} |
| `unrecognizedNodeProcesses` | {'int': 1362} |
| `unrecognizedNodePssKb` | {'int': 1362} |
| `unrecognizedOtherPssKb` | {'int': 1362} |
| `webBotAuthPssKb` | {'int': 1362} |
| `websockifyPssKb` | {'int': 1362} |
| `windowRouterPssKb` | {'int': 1362} |
| `x11vncPssKb` | {'int': 1362} |
| `xfcePanelPssKb` | {'int': 1362} |
| `xfwm4PssKb` | {'int': 1362} |
| `xvfbPssKb` | {'int': 1362} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1362 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
