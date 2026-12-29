# sandbox_telemetry_parse — 2026-12-29 20:07:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2000258 lines=2844
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1291 |
| `process_role_sample` | 1291 |
| `store_fuse_start` | 254 |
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
| `chromeBrowserPssKb` | {'int': 1291} |
| `chromeGpuPssKb` | {'int': 1291} |
| `chromeOtherPssKb` | {'int': 1291} |
| `chromeProcesses` | {'int': 1291} |
| `chromeProfiles` | {'int': 1291} |
| `chromeRendererMaxPssKb` | {'int': 1291} |
| `chromeRendererPssKb` | {'int': 1291} |
| `chromeRenderers` | {'int': 1291} |
| `chromeTabs` | {'int': 1291} |
| `chromeTabsProbedProfiles` | {'int': 1291} |
| `chromeUtilityPssKb` | {'int': 1291} |
| `desktopPssKb` | {'int': 1291} |
| `hostPssKb` | {'int': 1291} |
| `initMode` | {'str': 1291} |
| `kind` | {'str': 1291} |
| `memAvailableKb` | {'int': 1291} |
| `memTotalKb` | {'int': 1291} |
| `memoryTuning` | {'bool': 1291} |
| `otherPssKb` | {'int': 1291} |
| `processes` | {'int': 1291} |
| `pssFallbackProcesses` | {'int': 1291} |
| `pssShmemKb` | {'int': 1291} |
| `shmemKb` | {'int': 1291} |
| `systemdProcesses` | {'int': 1291} |
| `systemdPssKb` | {'int': 1291} |
| `tmpfsDevShmKb` | {'int': 1291} |
| `tmpfsOtherKb` | {'int': 1291} |
| `tmpfsRunKb` | {'int': 1291} |
| `tmpfsRunUserKb` | {'int': 1291} |
| `tmpfsTailnetKb` | {'int': 1291} |
| `tmpfsTotalUsedKb` | {'int': 1291} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1291} |
| `boundedLogPssKb` | {'int': 1291} |
| `boxNodeOtherPssKb` | {'int': 1291} |
| `boxSystemPssKb` | {'int': 1291} |
| `cookiePersistPssKb` | {'int': 1291} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1291} |
| `desktopOtherPssKb` | {'int': 1291} |
| `egressTunnelPssKb` | {'int': 1291} |
| `execDaemonPrimaryPssKb` | {'int': 1291} |
| `execDaemonWindowProcesses` | {'int': 1291} |
| `execDaemonWindowPssKb` | {'int': 1291} |
| `exitWatchPssKb` | {'int': 1291} |
| `kind` | {'str': 1291} |
| `memoryTuning` | {'bool': 1291} |
| `memoryWatchPssKb` | {'int': 1291} |
| `picomPssKb` | {'int': 1291} |
| `playwrightServerPssKb` | {'int': 1291} |
| `playwrightWorkerPssKb` | {'int': 1291} |
| `sandHostPssKb` | {'int': 1291} |
| `sessionSyncPssKb` | {'int': 1291} |
| `storeFusePssKb` | {'int': 1291} |
| `supervisorPssKb` | {'int': 1291} |
| `systemdJournaldPssKb` | {'int': 1291} |
| `systemdOtherPssKb` | {'int': 1291} |
| `trustAnchorsPssKb` | {'int': 1291} |
| `uaGovernorPssKb` | {'int': 1291} |
| `unrecognizedNodeProcesses` | {'int': 1291} |
| `unrecognizedNodePssKb` | {'int': 1291} |
| `unrecognizedOtherPssKb` | {'int': 1291} |
| `webBotAuthPssKb` | {'int': 1291} |
| `websockifyPssKb` | {'int': 1291} |
| `windowRouterPssKb` | {'int': 1291} |
| `x11vncPssKb` | {'int': 1291} |
| `xfcePanelPssKb` | {'int': 1291} |
| `xfwm4PssKb` | {'int': 1291} |
| `xvfbPssKb` | {'int': 1291} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 254} |
| `kind` | {'str': 254} |
| `source` | {'str': 254} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1291 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
