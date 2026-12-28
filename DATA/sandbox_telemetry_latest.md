# sandbox_telemetry_parse — 2026-12-28 22:37:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=558638 lines=804
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 360 |
| `process_role_sample` | 360 |
| `store_fuse_start` | 76 |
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
| `chromeBrowserPssKb` | {'int': 360} |
| `chromeGpuPssKb` | {'int': 360} |
| `chromeOtherPssKb` | {'int': 360} |
| `chromeProcesses` | {'int': 360} |
| `chromeProfiles` | {'int': 360} |
| `chromeRendererMaxPssKb` | {'int': 360} |
| `chromeRendererPssKb` | {'int': 360} |
| `chromeRenderers` | {'int': 360} |
| `chromeTabs` | {'int': 360} |
| `chromeTabsProbedProfiles` | {'int': 360} |
| `chromeUtilityPssKb` | {'int': 360} |
| `desktopPssKb` | {'int': 360} |
| `hostPssKb` | {'int': 360} |
| `initMode` | {'str': 360} |
| `kind` | {'str': 360} |
| `memAvailableKb` | {'int': 360} |
| `memTotalKb` | {'int': 360} |
| `memoryTuning` | {'bool': 360} |
| `otherPssKb` | {'int': 360} |
| `processes` | {'int': 360} |
| `pssFallbackProcesses` | {'int': 360} |
| `pssShmemKb` | {'int': 360} |
| `shmemKb` | {'int': 360} |
| `systemdProcesses` | {'int': 360} |
| `systemdPssKb` | {'int': 360} |
| `tmpfsDevShmKb` | {'int': 360} |
| `tmpfsOtherKb` | {'int': 360} |
| `tmpfsRunKb` | {'int': 360} |
| `tmpfsRunUserKb` | {'int': 360} |
| `tmpfsTailnetKb` | {'int': 360} |
| `tmpfsTotalUsedKb` | {'int': 360} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 360} |
| `boundedLogPssKb` | {'int': 360} |
| `boxNodeOtherPssKb` | {'int': 360} |
| `boxSystemPssKb` | {'int': 360} |
| `cookiePersistPssKb` | {'int': 360} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 360} |
| `desktopOtherPssKb` | {'int': 360} |
| `egressTunnelPssKb` | {'int': 360} |
| `execDaemonPrimaryPssKb` | {'int': 360} |
| `execDaemonWindowProcesses` | {'int': 360} |
| `execDaemonWindowPssKb` | {'int': 360} |
| `exitWatchPssKb` | {'int': 360} |
| `kind` | {'str': 360} |
| `memoryTuning` | {'bool': 360} |
| `memoryWatchPssKb` | {'int': 360} |
| `picomPssKb` | {'int': 360} |
| `playwrightServerPssKb` | {'int': 360} |
| `playwrightWorkerPssKb` | {'int': 360} |
| `sandHostPssKb` | {'int': 360} |
| `sessionSyncPssKb` | {'int': 360} |
| `storeFusePssKb` | {'int': 360} |
| `supervisorPssKb` | {'int': 360} |
| `systemdJournaldPssKb` | {'int': 360} |
| `systemdOtherPssKb` | {'int': 360} |
| `trustAnchorsPssKb` | {'int': 360} |
| `uaGovernorPssKb` | {'int': 360} |
| `unrecognizedNodeProcesses` | {'int': 360} |
| `unrecognizedNodePssKb` | {'int': 360} |
| `unrecognizedOtherPssKb` | {'int': 360} |
| `webBotAuthPssKb` | {'int': 360} |
| `websockifyPssKb` | {'int': 360} |
| `windowRouterPssKb` | {'int': 360} |
| `x11vncPssKb` | {'int': 360} |
| `xfcePanelPssKb` | {'int': 360} |
| `xfwm4PssKb` | {'int': 360} |
| `xvfbPssKb` | {'int': 360} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 76} |
| `kind` | {'str': 76} |
| `source` | {'str': 76} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=360 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
