# sandbox_telemetry_parse — 2026-12-30 17:35:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3430010 lines=4872
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2214 |
| `process_role_sample` | 2214 |
| `store_fuse_start` | 436 |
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
| `chromeBrowserPssKb` | {'int': 2214} |
| `chromeGpuPssKb` | {'int': 2214} |
| `chromeOtherPssKb` | {'int': 2214} |
| `chromeProcesses` | {'int': 2214} |
| `chromeProfiles` | {'int': 2214} |
| `chromeRendererMaxPssKb` | {'int': 2214} |
| `chromeRendererPssKb` | {'int': 2214} |
| `chromeRenderers` | {'int': 2214} |
| `chromeTabs` | {'int': 2214} |
| `chromeTabsProbedProfiles` | {'int': 2214} |
| `chromeUtilityPssKb` | {'int': 2214} |
| `desktopPssKb` | {'int': 2214} |
| `hostPssKb` | {'int': 2214} |
| `initMode` | {'str': 2214} |
| `kind` | {'str': 2214} |
| `memAvailableKb` | {'int': 2214} |
| `memTotalKb` | {'int': 2214} |
| `memoryTuning` | {'bool': 2214} |
| `otherPssKb` | {'int': 2214} |
| `processes` | {'int': 2214} |
| `pssFallbackProcesses` | {'int': 2214} |
| `pssShmemKb` | {'int': 2214} |
| `shmemKb` | {'int': 2214} |
| `systemdProcesses` | {'int': 2214} |
| `systemdPssKb` | {'int': 2214} |
| `tmpfsDevShmKb` | {'int': 2214} |
| `tmpfsOtherKb` | {'int': 2214} |
| `tmpfsRunKb` | {'int': 2214} |
| `tmpfsRunUserKb` | {'int': 2214} |
| `tmpfsTailnetKb` | {'int': 2214} |
| `tmpfsTotalUsedKb` | {'int': 2214} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2214} |
| `boundedLogPssKb` | {'int': 2214} |
| `boxNodeOtherPssKb` | {'int': 2214} |
| `boxSystemPssKb` | {'int': 2214} |
| `cookiePersistPssKb` | {'int': 2214} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2214} |
| `desktopOtherPssKb` | {'int': 2214} |
| `egressTunnelPssKb` | {'int': 2214} |
| `execDaemonPrimaryPssKb` | {'int': 2214} |
| `execDaemonWindowProcesses` | {'int': 2214} |
| `execDaemonWindowPssKb` | {'int': 2214} |
| `exitWatchPssKb` | {'int': 2214} |
| `kind` | {'str': 2214} |
| `memoryTuning` | {'bool': 2214} |
| `memoryWatchPssKb` | {'int': 2214} |
| `picomPssKb` | {'int': 2214} |
| `playwrightServerPssKb` | {'int': 2214} |
| `playwrightWorkerPssKb` | {'int': 2214} |
| `sandHostPssKb` | {'int': 2214} |
| `sessionSyncPssKb` | {'int': 2214} |
| `storeFusePssKb` | {'int': 2214} |
| `supervisorPssKb` | {'int': 2214} |
| `systemdJournaldPssKb` | {'int': 2214} |
| `systemdOtherPssKb` | {'int': 2214} |
| `trustAnchorsPssKb` | {'int': 2214} |
| `uaGovernorPssKb` | {'int': 2214} |
| `unrecognizedNodeProcesses` | {'int': 2214} |
| `unrecognizedNodePssKb` | {'int': 2214} |
| `unrecognizedOtherPssKb` | {'int': 2214} |
| `webBotAuthPssKb` | {'int': 2214} |
| `websockifyPssKb` | {'int': 2214} |
| `windowRouterPssKb` | {'int': 2214} |
| `x11vncPssKb` | {'int': 2214} |
| `xfcePanelPssKb` | {'int': 2214} |
| `xfwm4PssKb` | {'int': 2214} |
| `xvfbPssKb` | {'int': 2214} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 436} |
| `kind` | {'str': 436} |
| `source` | {'str': 436} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2214 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
