# sandbox_telemetry_parse — 2026-12-30 11:52:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3050171 lines=4329
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1969 |
| `process_role_sample` | 1969 |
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
| `chromeBrowserPssKb` | {'int': 1969} |
| `chromeGpuPssKb` | {'int': 1969} |
| `chromeOtherPssKb` | {'int': 1969} |
| `chromeProcesses` | {'int': 1969} |
| `chromeProfiles` | {'int': 1969} |
| `chromeRendererMaxPssKb` | {'int': 1969} |
| `chromeRendererPssKb` | {'int': 1969} |
| `chromeRenderers` | {'int': 1969} |
| `chromeTabs` | {'int': 1969} |
| `chromeTabsProbedProfiles` | {'int': 1969} |
| `chromeUtilityPssKb` | {'int': 1969} |
| `desktopPssKb` | {'int': 1969} |
| `hostPssKb` | {'int': 1969} |
| `initMode` | {'str': 1969} |
| `kind` | {'str': 1969} |
| `memAvailableKb` | {'int': 1969} |
| `memTotalKb` | {'int': 1969} |
| `memoryTuning` | {'bool': 1969} |
| `otherPssKb` | {'int': 1969} |
| `processes` | {'int': 1969} |
| `pssFallbackProcesses` | {'int': 1969} |
| `pssShmemKb` | {'int': 1969} |
| `shmemKb` | {'int': 1969} |
| `systemdProcesses` | {'int': 1969} |
| `systemdPssKb` | {'int': 1969} |
| `tmpfsDevShmKb` | {'int': 1969} |
| `tmpfsOtherKb` | {'int': 1969} |
| `tmpfsRunKb` | {'int': 1969} |
| `tmpfsRunUserKb` | {'int': 1969} |
| `tmpfsTailnetKb` | {'int': 1969} |
| `tmpfsTotalUsedKb` | {'int': 1969} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1969} |
| `boundedLogPssKb` | {'int': 1969} |
| `boxNodeOtherPssKb` | {'int': 1969} |
| `boxSystemPssKb` | {'int': 1969} |
| `cookiePersistPssKb` | {'int': 1969} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1969} |
| `desktopOtherPssKb` | {'int': 1969} |
| `egressTunnelPssKb` | {'int': 1969} |
| `execDaemonPrimaryPssKb` | {'int': 1969} |
| `execDaemonWindowProcesses` | {'int': 1969} |
| `execDaemonWindowPssKb` | {'int': 1969} |
| `exitWatchPssKb` | {'int': 1969} |
| `kind` | {'str': 1969} |
| `memoryTuning` | {'bool': 1969} |
| `memoryWatchPssKb` | {'int': 1969} |
| `picomPssKb` | {'int': 1969} |
| `playwrightServerPssKb` | {'int': 1969} |
| `playwrightWorkerPssKb` | {'int': 1969} |
| `sandHostPssKb` | {'int': 1969} |
| `sessionSyncPssKb` | {'int': 1969} |
| `storeFusePssKb` | {'int': 1969} |
| `supervisorPssKb` | {'int': 1969} |
| `systemdJournaldPssKb` | {'int': 1969} |
| `systemdOtherPssKb` | {'int': 1969} |
| `trustAnchorsPssKb` | {'int': 1969} |
| `uaGovernorPssKb` | {'int': 1969} |
| `unrecognizedNodeProcesses` | {'int': 1969} |
| `unrecognizedNodePssKb` | {'int': 1969} |
| `unrecognizedOtherPssKb` | {'int': 1969} |
| `webBotAuthPssKb` | {'int': 1969} |
| `websockifyPssKb` | {'int': 1969} |
| `windowRouterPssKb` | {'int': 1969} |
| `x11vncPssKb` | {'int': 1969} |
| `xfcePanelPssKb` | {'int': 1969} |
| `xfwm4PssKb` | {'int': 1969} |
| `xvfbPssKb` | {'int': 1969} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 383} |
| `kind` | {'str': 383} |
| `source` | {'str': 383} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1969 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
