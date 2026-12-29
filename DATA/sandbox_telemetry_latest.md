# sandbox_telemetry_parse — 2026-12-29 16:39:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1759123 lines=2509
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1135 |
| `process_role_sample` | 1135 |
| `store_fuse_start` | 231 |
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
| `chromeBrowserPssKb` | {'int': 1135} |
| `chromeGpuPssKb` | {'int': 1135} |
| `chromeOtherPssKb` | {'int': 1135} |
| `chromeProcesses` | {'int': 1135} |
| `chromeProfiles` | {'int': 1135} |
| `chromeRendererMaxPssKb` | {'int': 1135} |
| `chromeRendererPssKb` | {'int': 1135} |
| `chromeRenderers` | {'int': 1135} |
| `chromeTabs` | {'int': 1135} |
| `chromeTabsProbedProfiles` | {'int': 1135} |
| `chromeUtilityPssKb` | {'int': 1135} |
| `desktopPssKb` | {'int': 1135} |
| `hostPssKb` | {'int': 1135} |
| `initMode` | {'str': 1135} |
| `kind` | {'str': 1135} |
| `memAvailableKb` | {'int': 1135} |
| `memTotalKb` | {'int': 1135} |
| `memoryTuning` | {'bool': 1135} |
| `otherPssKb` | {'int': 1135} |
| `processes` | {'int': 1135} |
| `pssFallbackProcesses` | {'int': 1135} |
| `pssShmemKb` | {'int': 1135} |
| `shmemKb` | {'int': 1135} |
| `systemdProcesses` | {'int': 1135} |
| `systemdPssKb` | {'int': 1135} |
| `tmpfsDevShmKb` | {'int': 1135} |
| `tmpfsOtherKb` | {'int': 1135} |
| `tmpfsRunKb` | {'int': 1135} |
| `tmpfsRunUserKb` | {'int': 1135} |
| `tmpfsTailnetKb` | {'int': 1135} |
| `tmpfsTotalUsedKb` | {'int': 1135} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1135} |
| `boundedLogPssKb` | {'int': 1135} |
| `boxNodeOtherPssKb` | {'int': 1135} |
| `boxSystemPssKb` | {'int': 1135} |
| `cookiePersistPssKb` | {'int': 1135} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1135} |
| `desktopOtherPssKb` | {'int': 1135} |
| `egressTunnelPssKb` | {'int': 1135} |
| `execDaemonPrimaryPssKb` | {'int': 1135} |
| `execDaemonWindowProcesses` | {'int': 1135} |
| `execDaemonWindowPssKb` | {'int': 1135} |
| `exitWatchPssKb` | {'int': 1135} |
| `kind` | {'str': 1135} |
| `memoryTuning` | {'bool': 1135} |
| `memoryWatchPssKb` | {'int': 1135} |
| `picomPssKb` | {'int': 1135} |
| `playwrightServerPssKb` | {'int': 1135} |
| `playwrightWorkerPssKb` | {'int': 1135} |
| `sandHostPssKb` | {'int': 1135} |
| `sessionSyncPssKb` | {'int': 1135} |
| `storeFusePssKb` | {'int': 1135} |
| `supervisorPssKb` | {'int': 1135} |
| `systemdJournaldPssKb` | {'int': 1135} |
| `systemdOtherPssKb` | {'int': 1135} |
| `trustAnchorsPssKb` | {'int': 1135} |
| `uaGovernorPssKb` | {'int': 1135} |
| `unrecognizedNodeProcesses` | {'int': 1135} |
| `unrecognizedNodePssKb` | {'int': 1135} |
| `unrecognizedOtherPssKb` | {'int': 1135} |
| `webBotAuthPssKb` | {'int': 1135} |
| `websockifyPssKb` | {'int': 1135} |
| `windowRouterPssKb` | {'int': 1135} |
| `x11vncPssKb` | {'int': 1135} |
| `xfcePanelPssKb` | {'int': 1135} |
| `xfwm4PssKb` | {'int': 1135} |
| `xvfbPssKb` | {'int': 1135} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 231} |
| `kind` | {'str': 231} |
| `source` | {'str': 231} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1135 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
