# sandbox_telemetry_parse — 2026-12-28 23:28:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=626667 lines=899
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 404 |
| `process_role_sample` | 404 |
| `store_fuse_start` | 83 |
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
| `chromeBrowserPssKb` | {'int': 404} |
| `chromeGpuPssKb` | {'int': 404} |
| `chromeOtherPssKb` | {'int': 404} |
| `chromeProcesses` | {'int': 404} |
| `chromeProfiles` | {'int': 404} |
| `chromeRendererMaxPssKb` | {'int': 404} |
| `chromeRendererPssKb` | {'int': 404} |
| `chromeRenderers` | {'int': 404} |
| `chromeTabs` | {'int': 404} |
| `chromeTabsProbedProfiles` | {'int': 404} |
| `chromeUtilityPssKb` | {'int': 404} |
| `desktopPssKb` | {'int': 404} |
| `hostPssKb` | {'int': 404} |
| `initMode` | {'str': 404} |
| `kind` | {'str': 404} |
| `memAvailableKb` | {'int': 404} |
| `memTotalKb` | {'int': 404} |
| `memoryTuning` | {'bool': 404} |
| `otherPssKb` | {'int': 404} |
| `processes` | {'int': 404} |
| `pssFallbackProcesses` | {'int': 404} |
| `pssShmemKb` | {'int': 404} |
| `shmemKb` | {'int': 404} |
| `systemdProcesses` | {'int': 404} |
| `systemdPssKb` | {'int': 404} |
| `tmpfsDevShmKb` | {'int': 404} |
| `tmpfsOtherKb` | {'int': 404} |
| `tmpfsRunKb` | {'int': 404} |
| `tmpfsRunUserKb` | {'int': 404} |
| `tmpfsTailnetKb` | {'int': 404} |
| `tmpfsTotalUsedKb` | {'int': 404} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 404} |
| `boundedLogPssKb` | {'int': 404} |
| `boxNodeOtherPssKb` | {'int': 404} |
| `boxSystemPssKb` | {'int': 404} |
| `cookiePersistPssKb` | {'int': 404} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 404} |
| `desktopOtherPssKb` | {'int': 404} |
| `egressTunnelPssKb` | {'int': 404} |
| `execDaemonPrimaryPssKb` | {'int': 404} |
| `execDaemonWindowProcesses` | {'int': 404} |
| `execDaemonWindowPssKb` | {'int': 404} |
| `exitWatchPssKb` | {'int': 404} |
| `kind` | {'str': 404} |
| `memoryTuning` | {'bool': 404} |
| `memoryWatchPssKb` | {'int': 404} |
| `picomPssKb` | {'int': 404} |
| `playwrightServerPssKb` | {'int': 404} |
| `playwrightWorkerPssKb` | {'int': 404} |
| `sandHostPssKb` | {'int': 404} |
| `sessionSyncPssKb` | {'int': 404} |
| `storeFusePssKb` | {'int': 404} |
| `supervisorPssKb` | {'int': 404} |
| `systemdJournaldPssKb` | {'int': 404} |
| `systemdOtherPssKb` | {'int': 404} |
| `trustAnchorsPssKb` | {'int': 404} |
| `uaGovernorPssKb` | {'int': 404} |
| `unrecognizedNodeProcesses` | {'int': 404} |
| `unrecognizedNodePssKb` | {'int': 404} |
| `unrecognizedOtherPssKb` | {'int': 404} |
| `webBotAuthPssKb` | {'int': 404} |
| `websockifyPssKb` | {'int': 404} |
| `windowRouterPssKb` | {'int': 404} |
| `x11vncPssKb` | {'int': 404} |
| `xfcePanelPssKb` | {'int': 404} |
| `xfwm4PssKb` | {'int': 404} |
| `xvfbPssKb` | {'int': 404} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 83} |
| `kind` | {'str': 83} |
| `source` | {'str': 83} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=404 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
