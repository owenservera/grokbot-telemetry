# sandbox_telemetry_parse — 2026-12-29 18:21:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1875046 lines=2670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1210 |
| `process_role_sample` | 1210 |
| `store_fuse_start` | 242 |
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
| `chromeBrowserPssKb` | {'int': 1210} |
| `chromeGpuPssKb` | {'int': 1210} |
| `chromeOtherPssKb` | {'int': 1210} |
| `chromeProcesses` | {'int': 1210} |
| `chromeProfiles` | {'int': 1210} |
| `chromeRendererMaxPssKb` | {'int': 1210} |
| `chromeRendererPssKb` | {'int': 1210} |
| `chromeRenderers` | {'int': 1210} |
| `chromeTabs` | {'int': 1210} |
| `chromeTabsProbedProfiles` | {'int': 1210} |
| `chromeUtilityPssKb` | {'int': 1210} |
| `desktopPssKb` | {'int': 1210} |
| `hostPssKb` | {'int': 1210} |
| `initMode` | {'str': 1210} |
| `kind` | {'str': 1210} |
| `memAvailableKb` | {'int': 1210} |
| `memTotalKb` | {'int': 1210} |
| `memoryTuning` | {'bool': 1210} |
| `otherPssKb` | {'int': 1210} |
| `processes` | {'int': 1210} |
| `pssFallbackProcesses` | {'int': 1210} |
| `pssShmemKb` | {'int': 1210} |
| `shmemKb` | {'int': 1210} |
| `systemdProcesses` | {'int': 1210} |
| `systemdPssKb` | {'int': 1210} |
| `tmpfsDevShmKb` | {'int': 1210} |
| `tmpfsOtherKb` | {'int': 1210} |
| `tmpfsRunKb` | {'int': 1210} |
| `tmpfsRunUserKb` | {'int': 1210} |
| `tmpfsTailnetKb` | {'int': 1210} |
| `tmpfsTotalUsedKb` | {'int': 1210} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1210} |
| `boundedLogPssKb` | {'int': 1210} |
| `boxNodeOtherPssKb` | {'int': 1210} |
| `boxSystemPssKb` | {'int': 1210} |
| `cookiePersistPssKb` | {'int': 1210} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1210} |
| `desktopOtherPssKb` | {'int': 1210} |
| `egressTunnelPssKb` | {'int': 1210} |
| `execDaemonPrimaryPssKb` | {'int': 1210} |
| `execDaemonWindowProcesses` | {'int': 1210} |
| `execDaemonWindowPssKb` | {'int': 1210} |
| `exitWatchPssKb` | {'int': 1210} |
| `kind` | {'str': 1210} |
| `memoryTuning` | {'bool': 1210} |
| `memoryWatchPssKb` | {'int': 1210} |
| `picomPssKb` | {'int': 1210} |
| `playwrightServerPssKb` | {'int': 1210} |
| `playwrightWorkerPssKb` | {'int': 1210} |
| `sandHostPssKb` | {'int': 1210} |
| `sessionSyncPssKb` | {'int': 1210} |
| `storeFusePssKb` | {'int': 1210} |
| `supervisorPssKb` | {'int': 1210} |
| `systemdJournaldPssKb` | {'int': 1210} |
| `systemdOtherPssKb` | {'int': 1210} |
| `trustAnchorsPssKb` | {'int': 1210} |
| `uaGovernorPssKb` | {'int': 1210} |
| `unrecognizedNodeProcesses` | {'int': 1210} |
| `unrecognizedNodePssKb` | {'int': 1210} |
| `unrecognizedOtherPssKb` | {'int': 1210} |
| `webBotAuthPssKb` | {'int': 1210} |
| `websockifyPssKb` | {'int': 1210} |
| `windowRouterPssKb` | {'int': 1210} |
| `x11vncPssKb` | {'int': 1210} |
| `xfcePanelPssKb` | {'int': 1210} |
| `xfwm4PssKb` | {'int': 1210} |
| `xvfbPssKb` | {'int': 1210} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 242} |
| `kind` | {'str': 242} |
| `source` | {'str': 242} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1210 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
