# sandbox_telemetry_parse — 2026-12-29 21:37:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2107050 lines=2994
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1360 |
| `process_role_sample` | 1360 |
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
| `chromeBrowserPssKb` | {'int': 1360} |
| `chromeGpuPssKb` | {'int': 1360} |
| `chromeOtherPssKb` | {'int': 1360} |
| `chromeProcesses` | {'int': 1360} |
| `chromeProfiles` | {'int': 1360} |
| `chromeRendererMaxPssKb` | {'int': 1360} |
| `chromeRendererPssKb` | {'int': 1360} |
| `chromeRenderers` | {'int': 1360} |
| `chromeTabs` | {'int': 1360} |
| `chromeTabsProbedProfiles` | {'int': 1360} |
| `chromeUtilityPssKb` | {'int': 1360} |
| `desktopPssKb` | {'int': 1360} |
| `hostPssKb` | {'int': 1360} |
| `initMode` | {'str': 1360} |
| `kind` | {'str': 1360} |
| `memAvailableKb` | {'int': 1360} |
| `memTotalKb` | {'int': 1360} |
| `memoryTuning` | {'bool': 1360} |
| `otherPssKb` | {'int': 1360} |
| `processes` | {'int': 1360} |
| `pssFallbackProcesses` | {'int': 1360} |
| `pssShmemKb` | {'int': 1360} |
| `shmemKb` | {'int': 1360} |
| `systemdProcesses` | {'int': 1360} |
| `systemdPssKb` | {'int': 1360} |
| `tmpfsDevShmKb` | {'int': 1360} |
| `tmpfsOtherKb` | {'int': 1360} |
| `tmpfsRunKb` | {'int': 1360} |
| `tmpfsRunUserKb` | {'int': 1360} |
| `tmpfsTailnetKb` | {'int': 1360} |
| `tmpfsTotalUsedKb` | {'int': 1360} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1360} |
| `boundedLogPssKb` | {'int': 1360} |
| `boxNodeOtherPssKb` | {'int': 1360} |
| `boxSystemPssKb` | {'int': 1360} |
| `cookiePersistPssKb` | {'int': 1360} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1360} |
| `desktopOtherPssKb` | {'int': 1360} |
| `egressTunnelPssKb` | {'int': 1360} |
| `execDaemonPrimaryPssKb` | {'int': 1360} |
| `execDaemonWindowProcesses` | {'int': 1360} |
| `execDaemonWindowPssKb` | {'int': 1360} |
| `exitWatchPssKb` | {'int': 1360} |
| `kind` | {'str': 1360} |
| `memoryTuning` | {'bool': 1360} |
| `memoryWatchPssKb` | {'int': 1360} |
| `picomPssKb` | {'int': 1360} |
| `playwrightServerPssKb` | {'int': 1360} |
| `playwrightWorkerPssKb` | {'int': 1360} |
| `sandHostPssKb` | {'int': 1360} |
| `sessionSyncPssKb` | {'int': 1360} |
| `storeFusePssKb` | {'int': 1360} |
| `supervisorPssKb` | {'int': 1360} |
| `systemdJournaldPssKb` | {'int': 1360} |
| `systemdOtherPssKb` | {'int': 1360} |
| `trustAnchorsPssKb` | {'int': 1360} |
| `uaGovernorPssKb` | {'int': 1360} |
| `unrecognizedNodeProcesses` | {'int': 1360} |
| `unrecognizedNodePssKb` | {'int': 1360} |
| `unrecognizedOtherPssKb` | {'int': 1360} |
| `webBotAuthPssKb` | {'int': 1360} |
| `websockifyPssKb` | {'int': 1360} |
| `windowRouterPssKb` | {'int': 1360} |
| `x11vncPssKb` | {'int': 1360} |
| `xfcePanelPssKb` | {'int': 1360} |
| `xfwm4PssKb` | {'int': 1360} |
| `xvfbPssKb` | {'int': 1360} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 266} |
| `kind` | {'str': 266} |
| `source` | {'str': 266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1360 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
