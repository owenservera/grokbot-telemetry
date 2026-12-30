# sandbox_telemetry_parse — 2026-12-30 11:48:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3044027 lines=4321
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1965 |
| `process_role_sample` | 1965 |
| `store_fuse_start` | 383 |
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
| `chromeBrowserPssKb` | {'int': 1965} |
| `chromeGpuPssKb` | {'int': 1965} |
| `chromeOtherPssKb` | {'int': 1965} |
| `chromeProcesses` | {'int': 1965} |
| `chromeProfiles` | {'int': 1965} |
| `chromeRendererMaxPssKb` | {'int': 1965} |
| `chromeRendererPssKb` | {'int': 1965} |
| `chromeRenderers` | {'int': 1965} |
| `chromeTabs` | {'int': 1965} |
| `chromeTabsProbedProfiles` | {'int': 1965} |
| `chromeUtilityPssKb` | {'int': 1965} |
| `desktopPssKb` | {'int': 1965} |
| `hostPssKb` | {'int': 1965} |
| `initMode` | {'str': 1965} |
| `kind` | {'str': 1965} |
| `memAvailableKb` | {'int': 1965} |
| `memTotalKb` | {'int': 1965} |
| `memoryTuning` | {'bool': 1965} |
| `otherPssKb` | {'int': 1965} |
| `processes` | {'int': 1965} |
| `pssFallbackProcesses` | {'int': 1965} |
| `pssShmemKb` | {'int': 1965} |
| `shmemKb` | {'int': 1965} |
| `systemdProcesses` | {'int': 1965} |
| `systemdPssKb` | {'int': 1965} |
| `tmpfsDevShmKb` | {'int': 1965} |
| `tmpfsOtherKb` | {'int': 1965} |
| `tmpfsRunKb` | {'int': 1965} |
| `tmpfsRunUserKb` | {'int': 1965} |
| `tmpfsTailnetKb` | {'int': 1965} |
| `tmpfsTotalUsedKb` | {'int': 1965} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1965} |
| `boundedLogPssKb` | {'int': 1965} |
| `boxNodeOtherPssKb` | {'int': 1965} |
| `boxSystemPssKb` | {'int': 1965} |
| `cookiePersistPssKb` | {'int': 1965} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1965} |
| `desktopOtherPssKb` | {'int': 1965} |
| `egressTunnelPssKb` | {'int': 1965} |
| `execDaemonPrimaryPssKb` | {'int': 1965} |
| `execDaemonWindowProcesses` | {'int': 1965} |
| `execDaemonWindowPssKb` | {'int': 1965} |
| `exitWatchPssKb` | {'int': 1965} |
| `kind` | {'str': 1965} |
| `memoryTuning` | {'bool': 1965} |
| `memoryWatchPssKb` | {'int': 1965} |
| `picomPssKb` | {'int': 1965} |
| `playwrightServerPssKb` | {'int': 1965} |
| `playwrightWorkerPssKb` | {'int': 1965} |
| `sandHostPssKb` | {'int': 1965} |
| `sessionSyncPssKb` | {'int': 1965} |
| `storeFusePssKb` | {'int': 1965} |
| `supervisorPssKb` | {'int': 1965} |
| `systemdJournaldPssKb` | {'int': 1965} |
| `systemdOtherPssKb` | {'int': 1965} |
| `trustAnchorsPssKb` | {'int': 1965} |
| `uaGovernorPssKb` | {'int': 1965} |
| `unrecognizedNodeProcesses` | {'int': 1965} |
| `unrecognizedNodePssKb` | {'int': 1965} |
| `unrecognizedOtherPssKb` | {'int': 1965} |
| `webBotAuthPssKb` | {'int': 1965} |
| `websockifyPssKb` | {'int': 1965} |
| `windowRouterPssKb` | {'int': 1965} |
| `x11vncPssKb` | {'int': 1965} |
| `xfcePanelPssKb` | {'int': 1965} |
| `xfwm4PssKb` | {'int': 1965} |
| `xvfbPssKb` | {'int': 1965} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 383} |
| `kind` | {'str': 383} |
| `source` | {'str': 383} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1965 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
