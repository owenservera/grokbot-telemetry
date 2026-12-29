# sandbox_telemetry_parse — 2026-12-29 20:40:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2040547 lines=2901
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1317 |
| `process_role_sample` | 1317 |
| `store_fuse_start` | 259 |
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
| `chromeBrowserPssKb` | {'int': 1317} |
| `chromeGpuPssKb` | {'int': 1317} |
| `chromeOtherPssKb` | {'int': 1317} |
| `chromeProcesses` | {'int': 1317} |
| `chromeProfiles` | {'int': 1317} |
| `chromeRendererMaxPssKb` | {'int': 1317} |
| `chromeRendererPssKb` | {'int': 1317} |
| `chromeRenderers` | {'int': 1317} |
| `chromeTabs` | {'int': 1317} |
| `chromeTabsProbedProfiles` | {'int': 1317} |
| `chromeUtilityPssKb` | {'int': 1317} |
| `desktopPssKb` | {'int': 1317} |
| `hostPssKb` | {'int': 1317} |
| `initMode` | {'str': 1317} |
| `kind` | {'str': 1317} |
| `memAvailableKb` | {'int': 1317} |
| `memTotalKb` | {'int': 1317} |
| `memoryTuning` | {'bool': 1317} |
| `otherPssKb` | {'int': 1317} |
| `processes` | {'int': 1317} |
| `pssFallbackProcesses` | {'int': 1317} |
| `pssShmemKb` | {'int': 1317} |
| `shmemKb` | {'int': 1317} |
| `systemdProcesses` | {'int': 1317} |
| `systemdPssKb` | {'int': 1317} |
| `tmpfsDevShmKb` | {'int': 1317} |
| `tmpfsOtherKb` | {'int': 1317} |
| `tmpfsRunKb` | {'int': 1317} |
| `tmpfsRunUserKb` | {'int': 1317} |
| `tmpfsTailnetKb` | {'int': 1317} |
| `tmpfsTotalUsedKb` | {'int': 1317} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1317} |
| `boundedLogPssKb` | {'int': 1317} |
| `boxNodeOtherPssKb` | {'int': 1317} |
| `boxSystemPssKb` | {'int': 1317} |
| `cookiePersistPssKb` | {'int': 1317} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1317} |
| `desktopOtherPssKb` | {'int': 1317} |
| `egressTunnelPssKb` | {'int': 1317} |
| `execDaemonPrimaryPssKb` | {'int': 1317} |
| `execDaemonWindowProcesses` | {'int': 1317} |
| `execDaemonWindowPssKb` | {'int': 1317} |
| `exitWatchPssKb` | {'int': 1317} |
| `kind` | {'str': 1317} |
| `memoryTuning` | {'bool': 1317} |
| `memoryWatchPssKb` | {'int': 1317} |
| `picomPssKb` | {'int': 1317} |
| `playwrightServerPssKb` | {'int': 1317} |
| `playwrightWorkerPssKb` | {'int': 1317} |
| `sandHostPssKb` | {'int': 1317} |
| `sessionSyncPssKb` | {'int': 1317} |
| `storeFusePssKb` | {'int': 1317} |
| `supervisorPssKb` | {'int': 1317} |
| `systemdJournaldPssKb` | {'int': 1317} |
| `systemdOtherPssKb` | {'int': 1317} |
| `trustAnchorsPssKb` | {'int': 1317} |
| `uaGovernorPssKb` | {'int': 1317} |
| `unrecognizedNodeProcesses` | {'int': 1317} |
| `unrecognizedNodePssKb` | {'int': 1317} |
| `unrecognizedOtherPssKb` | {'int': 1317} |
| `webBotAuthPssKb` | {'int': 1317} |
| `websockifyPssKb` | {'int': 1317} |
| `windowRouterPssKb` | {'int': 1317} |
| `x11vncPssKb` | {'int': 1317} |
| `xfcePanelPssKb` | {'int': 1317} |
| `xfwm4PssKb` | {'int': 1317} |
| `xvfbPssKb` | {'int': 1317} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 259} |
| `kind` | {'str': 259} |
| `source` | {'str': 259} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1317 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
