# sandbox_telemetry_parse — 2026-12-29 19:18:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1941470 lines=2762
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1253 |
| `process_role_sample` | 1253 |
| `store_fuse_start` | 248 |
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
| `chromeBrowserPssKb` | {'int': 1253} |
| `chromeGpuPssKb` | {'int': 1253} |
| `chromeOtherPssKb` | {'int': 1253} |
| `chromeProcesses` | {'int': 1253} |
| `chromeProfiles` | {'int': 1253} |
| `chromeRendererMaxPssKb` | {'int': 1253} |
| `chromeRendererPssKb` | {'int': 1253} |
| `chromeRenderers` | {'int': 1253} |
| `chromeTabs` | {'int': 1253} |
| `chromeTabsProbedProfiles` | {'int': 1253} |
| `chromeUtilityPssKb` | {'int': 1253} |
| `desktopPssKb` | {'int': 1253} |
| `hostPssKb` | {'int': 1253} |
| `initMode` | {'str': 1253} |
| `kind` | {'str': 1253} |
| `memAvailableKb` | {'int': 1253} |
| `memTotalKb` | {'int': 1253} |
| `memoryTuning` | {'bool': 1253} |
| `otherPssKb` | {'int': 1253} |
| `processes` | {'int': 1253} |
| `pssFallbackProcesses` | {'int': 1253} |
| `pssShmemKb` | {'int': 1253} |
| `shmemKb` | {'int': 1253} |
| `systemdProcesses` | {'int': 1253} |
| `systemdPssKb` | {'int': 1253} |
| `tmpfsDevShmKb` | {'int': 1253} |
| `tmpfsOtherKb` | {'int': 1253} |
| `tmpfsRunKb` | {'int': 1253} |
| `tmpfsRunUserKb` | {'int': 1253} |
| `tmpfsTailnetKb` | {'int': 1253} |
| `tmpfsTotalUsedKb` | {'int': 1253} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1253} |
| `boundedLogPssKb` | {'int': 1253} |
| `boxNodeOtherPssKb` | {'int': 1253} |
| `boxSystemPssKb` | {'int': 1253} |
| `cookiePersistPssKb` | {'int': 1253} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1253} |
| `desktopOtherPssKb` | {'int': 1253} |
| `egressTunnelPssKb` | {'int': 1253} |
| `execDaemonPrimaryPssKb` | {'int': 1253} |
| `execDaemonWindowProcesses` | {'int': 1253} |
| `execDaemonWindowPssKb` | {'int': 1253} |
| `exitWatchPssKb` | {'int': 1253} |
| `kind` | {'str': 1253} |
| `memoryTuning` | {'bool': 1253} |
| `memoryWatchPssKb` | {'int': 1253} |
| `picomPssKb` | {'int': 1253} |
| `playwrightServerPssKb` | {'int': 1253} |
| `playwrightWorkerPssKb` | {'int': 1253} |
| `sandHostPssKb` | {'int': 1253} |
| `sessionSyncPssKb` | {'int': 1253} |
| `storeFusePssKb` | {'int': 1253} |
| `supervisorPssKb` | {'int': 1253} |
| `systemdJournaldPssKb` | {'int': 1253} |
| `systemdOtherPssKb` | {'int': 1253} |
| `trustAnchorsPssKb` | {'int': 1253} |
| `uaGovernorPssKb` | {'int': 1253} |
| `unrecognizedNodeProcesses` | {'int': 1253} |
| `unrecognizedNodePssKb` | {'int': 1253} |
| `unrecognizedOtherPssKb` | {'int': 1253} |
| `webBotAuthPssKb` | {'int': 1253} |
| `websockifyPssKb` | {'int': 1253} |
| `windowRouterPssKb` | {'int': 1253} |
| `x11vncPssKb` | {'int': 1253} |
| `xfcePanelPssKb` | {'int': 1253} |
| `xfwm4PssKb` | {'int': 1253} |
| `xvfbPssKb` | {'int': 1253} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 248} |
| `kind` | {'str': 248} |
| `source` | {'str': 248} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1253 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
