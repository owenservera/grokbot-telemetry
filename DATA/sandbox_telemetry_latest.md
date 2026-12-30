# sandbox_telemetry_parse — 2026-12-30 02:08:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2396770 lines=3406
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1547 |
| `process_role_sample` | 1547 |
| `store_fuse_start` | 304 |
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
| `chromeBrowserPssKb` | {'int': 1547} |
| `chromeGpuPssKb` | {'int': 1547} |
| `chromeOtherPssKb` | {'int': 1547} |
| `chromeProcesses` | {'int': 1547} |
| `chromeProfiles` | {'int': 1547} |
| `chromeRendererMaxPssKb` | {'int': 1547} |
| `chromeRendererPssKb` | {'int': 1547} |
| `chromeRenderers` | {'int': 1547} |
| `chromeTabs` | {'int': 1547} |
| `chromeTabsProbedProfiles` | {'int': 1547} |
| `chromeUtilityPssKb` | {'int': 1547} |
| `desktopPssKb` | {'int': 1547} |
| `hostPssKb` | {'int': 1547} |
| `initMode` | {'str': 1547} |
| `kind` | {'str': 1547} |
| `memAvailableKb` | {'int': 1547} |
| `memTotalKb` | {'int': 1547} |
| `memoryTuning` | {'bool': 1547} |
| `otherPssKb` | {'int': 1547} |
| `processes` | {'int': 1547} |
| `pssFallbackProcesses` | {'int': 1547} |
| `pssShmemKb` | {'int': 1547} |
| `shmemKb` | {'int': 1547} |
| `systemdProcesses` | {'int': 1547} |
| `systemdPssKb` | {'int': 1547} |
| `tmpfsDevShmKb` | {'int': 1547} |
| `tmpfsOtherKb` | {'int': 1547} |
| `tmpfsRunKb` | {'int': 1547} |
| `tmpfsRunUserKb` | {'int': 1547} |
| `tmpfsTailnetKb` | {'int': 1547} |
| `tmpfsTotalUsedKb` | {'int': 1547} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1547} |
| `boundedLogPssKb` | {'int': 1547} |
| `boxNodeOtherPssKb` | {'int': 1547} |
| `boxSystemPssKb` | {'int': 1547} |
| `cookiePersistPssKb` | {'int': 1547} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1547} |
| `desktopOtherPssKb` | {'int': 1547} |
| `egressTunnelPssKb` | {'int': 1547} |
| `execDaemonPrimaryPssKb` | {'int': 1547} |
| `execDaemonWindowProcesses` | {'int': 1547} |
| `execDaemonWindowPssKb` | {'int': 1547} |
| `exitWatchPssKb` | {'int': 1547} |
| `kind` | {'str': 1547} |
| `memoryTuning` | {'bool': 1547} |
| `memoryWatchPssKb` | {'int': 1547} |
| `picomPssKb` | {'int': 1547} |
| `playwrightServerPssKb` | {'int': 1547} |
| `playwrightWorkerPssKb` | {'int': 1547} |
| `sandHostPssKb` | {'int': 1547} |
| `sessionSyncPssKb` | {'int': 1547} |
| `storeFusePssKb` | {'int': 1547} |
| `supervisorPssKb` | {'int': 1547} |
| `systemdJournaldPssKb` | {'int': 1547} |
| `systemdOtherPssKb` | {'int': 1547} |
| `trustAnchorsPssKb` | {'int': 1547} |
| `uaGovernorPssKb` | {'int': 1547} |
| `unrecognizedNodeProcesses` | {'int': 1547} |
| `unrecognizedNodePssKb` | {'int': 1547} |
| `unrecognizedOtherPssKb` | {'int': 1547} |
| `webBotAuthPssKb` | {'int': 1547} |
| `websockifyPssKb` | {'int': 1547} |
| `windowRouterPssKb` | {'int': 1547} |
| `x11vncPssKb` | {'int': 1547} |
| `xfcePanelPssKb` | {'int': 1547} |
| `xfwm4PssKb` | {'int': 1547} |
| `xvfbPssKb` | {'int': 1547} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 304} |
| `kind` | {'str': 304} |
| `source` | {'str': 304} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1547 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
