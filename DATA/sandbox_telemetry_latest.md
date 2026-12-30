# sandbox_telemetry_parse — 2026-12-30 02:25:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2418307 lines=3435
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1561 |
| `process_role_sample` | 1561 |
| `store_fuse_start` | 305 |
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
| `chromeBrowserPssKb` | {'int': 1561} |
| `chromeGpuPssKb` | {'int': 1561} |
| `chromeOtherPssKb` | {'int': 1561} |
| `chromeProcesses` | {'int': 1561} |
| `chromeProfiles` | {'int': 1561} |
| `chromeRendererMaxPssKb` | {'int': 1561} |
| `chromeRendererPssKb` | {'int': 1561} |
| `chromeRenderers` | {'int': 1561} |
| `chromeTabs` | {'int': 1561} |
| `chromeTabsProbedProfiles` | {'int': 1561} |
| `chromeUtilityPssKb` | {'int': 1561} |
| `desktopPssKb` | {'int': 1561} |
| `hostPssKb` | {'int': 1561} |
| `initMode` | {'str': 1561} |
| `kind` | {'str': 1561} |
| `memAvailableKb` | {'int': 1561} |
| `memTotalKb` | {'int': 1561} |
| `memoryTuning` | {'bool': 1561} |
| `otherPssKb` | {'int': 1561} |
| `processes` | {'int': 1561} |
| `pssFallbackProcesses` | {'int': 1561} |
| `pssShmemKb` | {'int': 1561} |
| `shmemKb` | {'int': 1561} |
| `systemdProcesses` | {'int': 1561} |
| `systemdPssKb` | {'int': 1561} |
| `tmpfsDevShmKb` | {'int': 1561} |
| `tmpfsOtherKb` | {'int': 1561} |
| `tmpfsRunKb` | {'int': 1561} |
| `tmpfsRunUserKb` | {'int': 1561} |
| `tmpfsTailnetKb` | {'int': 1561} |
| `tmpfsTotalUsedKb` | {'int': 1561} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1561} |
| `boundedLogPssKb` | {'int': 1561} |
| `boxNodeOtherPssKb` | {'int': 1561} |
| `boxSystemPssKb` | {'int': 1561} |
| `cookiePersistPssKb` | {'int': 1561} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1561} |
| `desktopOtherPssKb` | {'int': 1561} |
| `egressTunnelPssKb` | {'int': 1561} |
| `execDaemonPrimaryPssKb` | {'int': 1561} |
| `execDaemonWindowProcesses` | {'int': 1561} |
| `execDaemonWindowPssKb` | {'int': 1561} |
| `exitWatchPssKb` | {'int': 1561} |
| `kind` | {'str': 1561} |
| `memoryTuning` | {'bool': 1561} |
| `memoryWatchPssKb` | {'int': 1561} |
| `picomPssKb` | {'int': 1561} |
| `playwrightServerPssKb` | {'int': 1561} |
| `playwrightWorkerPssKb` | {'int': 1561} |
| `sandHostPssKb` | {'int': 1561} |
| `sessionSyncPssKb` | {'int': 1561} |
| `storeFusePssKb` | {'int': 1561} |
| `supervisorPssKb` | {'int': 1561} |
| `systemdJournaldPssKb` | {'int': 1561} |
| `systemdOtherPssKb` | {'int': 1561} |
| `trustAnchorsPssKb` | {'int': 1561} |
| `uaGovernorPssKb` | {'int': 1561} |
| `unrecognizedNodeProcesses` | {'int': 1561} |
| `unrecognizedNodePssKb` | {'int': 1561} |
| `unrecognizedOtherPssKb` | {'int': 1561} |
| `webBotAuthPssKb` | {'int': 1561} |
| `websockifyPssKb` | {'int': 1561} |
| `windowRouterPssKb` | {'int': 1561} |
| `x11vncPssKb` | {'int': 1561} |
| `xfcePanelPssKb` | {'int': 1561} |
| `xfwm4PssKb` | {'int': 1561} |
| `xvfbPssKb` | {'int': 1561} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 305} |
| `kind` | {'str': 305} |
| `source` | {'str': 305} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1561 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
