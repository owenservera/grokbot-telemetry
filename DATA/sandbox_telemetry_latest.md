# sandbox_telemetry_parse — 2026-12-30 09:15:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2879633 lines=4086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1859 |
| `process_role_sample` | 1859 |
| `store_fuse_start` | 360 |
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
| `chromeBrowserPssKb` | {'int': 1859} |
| `chromeGpuPssKb` | {'int': 1859} |
| `chromeOtherPssKb` | {'int': 1859} |
| `chromeProcesses` | {'int': 1859} |
| `chromeProfiles` | {'int': 1859} |
| `chromeRendererMaxPssKb` | {'int': 1859} |
| `chromeRendererPssKb` | {'int': 1859} |
| `chromeRenderers` | {'int': 1859} |
| `chromeTabs` | {'int': 1859} |
| `chromeTabsProbedProfiles` | {'int': 1859} |
| `chromeUtilityPssKb` | {'int': 1859} |
| `desktopPssKb` | {'int': 1859} |
| `hostPssKb` | {'int': 1859} |
| `initMode` | {'str': 1859} |
| `kind` | {'str': 1859} |
| `memAvailableKb` | {'int': 1859} |
| `memTotalKb` | {'int': 1859} |
| `memoryTuning` | {'bool': 1859} |
| `otherPssKb` | {'int': 1859} |
| `processes` | {'int': 1859} |
| `pssFallbackProcesses` | {'int': 1859} |
| `pssShmemKb` | {'int': 1859} |
| `shmemKb` | {'int': 1859} |
| `systemdProcesses` | {'int': 1859} |
| `systemdPssKb` | {'int': 1859} |
| `tmpfsDevShmKb` | {'int': 1859} |
| `tmpfsOtherKb` | {'int': 1859} |
| `tmpfsRunKb` | {'int': 1859} |
| `tmpfsRunUserKb` | {'int': 1859} |
| `tmpfsTailnetKb` | {'int': 1859} |
| `tmpfsTotalUsedKb` | {'int': 1859} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1859} |
| `boundedLogPssKb` | {'int': 1859} |
| `boxNodeOtherPssKb` | {'int': 1859} |
| `boxSystemPssKb` | {'int': 1859} |
| `cookiePersistPssKb` | {'int': 1859} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1859} |
| `desktopOtherPssKb` | {'int': 1859} |
| `egressTunnelPssKb` | {'int': 1859} |
| `execDaemonPrimaryPssKb` | {'int': 1859} |
| `execDaemonWindowProcesses` | {'int': 1859} |
| `execDaemonWindowPssKb` | {'int': 1859} |
| `exitWatchPssKb` | {'int': 1859} |
| `kind` | {'str': 1859} |
| `memoryTuning` | {'bool': 1859} |
| `memoryWatchPssKb` | {'int': 1859} |
| `picomPssKb` | {'int': 1859} |
| `playwrightServerPssKb` | {'int': 1859} |
| `playwrightWorkerPssKb` | {'int': 1859} |
| `sandHostPssKb` | {'int': 1859} |
| `sessionSyncPssKb` | {'int': 1859} |
| `storeFusePssKb` | {'int': 1859} |
| `supervisorPssKb` | {'int': 1859} |
| `systemdJournaldPssKb` | {'int': 1859} |
| `systemdOtherPssKb` | {'int': 1859} |
| `trustAnchorsPssKb` | {'int': 1859} |
| `uaGovernorPssKb` | {'int': 1859} |
| `unrecognizedNodeProcesses` | {'int': 1859} |
| `unrecognizedNodePssKb` | {'int': 1859} |
| `unrecognizedOtherPssKb` | {'int': 1859} |
| `webBotAuthPssKb` | {'int': 1859} |
| `websockifyPssKb` | {'int': 1859} |
| `windowRouterPssKb` | {'int': 1859} |
| `x11vncPssKb` | {'int': 1859} |
| `xfcePanelPssKb` | {'int': 1859} |
| `xfwm4PssKb` | {'int': 1859} |
| `xvfbPssKb` | {'int': 1859} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 360} |
| `kind` | {'str': 360} |
| `source` | {'str': 360} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1859 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
