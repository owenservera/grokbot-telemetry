# sandbox_telemetry_parse — 2026-12-30 07:28:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2772589 lines=3932
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1790 |
| `process_role_sample` | 1790 |
| `store_fuse_start` | 344 |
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
| `chromeBrowserPssKb` | {'int': 1790} |
| `chromeGpuPssKb` | {'int': 1790} |
| `chromeOtherPssKb` | {'int': 1790} |
| `chromeProcesses` | {'int': 1790} |
| `chromeProfiles` | {'int': 1790} |
| `chromeRendererMaxPssKb` | {'int': 1790} |
| `chromeRendererPssKb` | {'int': 1790} |
| `chromeRenderers` | {'int': 1790} |
| `chromeTabs` | {'int': 1790} |
| `chromeTabsProbedProfiles` | {'int': 1790} |
| `chromeUtilityPssKb` | {'int': 1790} |
| `desktopPssKb` | {'int': 1790} |
| `hostPssKb` | {'int': 1790} |
| `initMode` | {'str': 1790} |
| `kind` | {'str': 1790} |
| `memAvailableKb` | {'int': 1790} |
| `memTotalKb` | {'int': 1790} |
| `memoryTuning` | {'bool': 1790} |
| `otherPssKb` | {'int': 1790} |
| `processes` | {'int': 1790} |
| `pssFallbackProcesses` | {'int': 1790} |
| `pssShmemKb` | {'int': 1790} |
| `shmemKb` | {'int': 1790} |
| `systemdProcesses` | {'int': 1790} |
| `systemdPssKb` | {'int': 1790} |
| `tmpfsDevShmKb` | {'int': 1790} |
| `tmpfsOtherKb` | {'int': 1790} |
| `tmpfsRunKb` | {'int': 1790} |
| `tmpfsRunUserKb` | {'int': 1790} |
| `tmpfsTailnetKb` | {'int': 1790} |
| `tmpfsTotalUsedKb` | {'int': 1790} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1790} |
| `boundedLogPssKb` | {'int': 1790} |
| `boxNodeOtherPssKb` | {'int': 1790} |
| `boxSystemPssKb` | {'int': 1790} |
| `cookiePersistPssKb` | {'int': 1790} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1790} |
| `desktopOtherPssKb` | {'int': 1790} |
| `egressTunnelPssKb` | {'int': 1790} |
| `execDaemonPrimaryPssKb` | {'int': 1790} |
| `execDaemonWindowProcesses` | {'int': 1790} |
| `execDaemonWindowPssKb` | {'int': 1790} |
| `exitWatchPssKb` | {'int': 1790} |
| `kind` | {'str': 1790} |
| `memoryTuning` | {'bool': 1790} |
| `memoryWatchPssKb` | {'int': 1790} |
| `picomPssKb` | {'int': 1790} |
| `playwrightServerPssKb` | {'int': 1790} |
| `playwrightWorkerPssKb` | {'int': 1790} |
| `sandHostPssKb` | {'int': 1790} |
| `sessionSyncPssKb` | {'int': 1790} |
| `storeFusePssKb` | {'int': 1790} |
| `supervisorPssKb` | {'int': 1790} |
| `systemdJournaldPssKb` | {'int': 1790} |
| `systemdOtherPssKb` | {'int': 1790} |
| `trustAnchorsPssKb` | {'int': 1790} |
| `uaGovernorPssKb` | {'int': 1790} |
| `unrecognizedNodeProcesses` | {'int': 1790} |
| `unrecognizedNodePssKb` | {'int': 1790} |
| `unrecognizedOtherPssKb` | {'int': 1790} |
| `webBotAuthPssKb` | {'int': 1790} |
| `websockifyPssKb` | {'int': 1790} |
| `windowRouterPssKb` | {'int': 1790} |
| `x11vncPssKb` | {'int': 1790} |
| `xfcePanelPssKb` | {'int': 1790} |
| `xfwm4PssKb` | {'int': 1790} |
| `xvfbPssKb` | {'int': 1790} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 344} |
| `kind` | {'str': 344} |
| `source` | {'str': 344} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1790 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
