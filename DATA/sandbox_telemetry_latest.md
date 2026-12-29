# sandbox_telemetry_parse — 2026-12-29 11:41:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1440014 lines=2053
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 929 |
| `process_role_sample` | 929 |
| `store_fuse_start` | 187 |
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
| `chromeBrowserPssKb` | {'int': 929} |
| `chromeGpuPssKb` | {'int': 929} |
| `chromeOtherPssKb` | {'int': 929} |
| `chromeProcesses` | {'int': 929} |
| `chromeProfiles` | {'int': 929} |
| `chromeRendererMaxPssKb` | {'int': 929} |
| `chromeRendererPssKb` | {'int': 929} |
| `chromeRenderers` | {'int': 929} |
| `chromeTabs` | {'int': 929} |
| `chromeTabsProbedProfiles` | {'int': 929} |
| `chromeUtilityPssKb` | {'int': 929} |
| `desktopPssKb` | {'int': 929} |
| `hostPssKb` | {'int': 929} |
| `initMode` | {'str': 929} |
| `kind` | {'str': 929} |
| `memAvailableKb` | {'int': 929} |
| `memTotalKb` | {'int': 929} |
| `memoryTuning` | {'bool': 929} |
| `otherPssKb` | {'int': 929} |
| `processes` | {'int': 929} |
| `pssFallbackProcesses` | {'int': 929} |
| `pssShmemKb` | {'int': 929} |
| `shmemKb` | {'int': 929} |
| `systemdProcesses` | {'int': 929} |
| `systemdPssKb` | {'int': 929} |
| `tmpfsDevShmKb` | {'int': 929} |
| `tmpfsOtherKb` | {'int': 929} |
| `tmpfsRunKb` | {'int': 929} |
| `tmpfsRunUserKb` | {'int': 929} |
| `tmpfsTailnetKb` | {'int': 929} |
| `tmpfsTotalUsedKb` | {'int': 929} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 929} |
| `boundedLogPssKb` | {'int': 929} |
| `boxNodeOtherPssKb` | {'int': 929} |
| `boxSystemPssKb` | {'int': 929} |
| `cookiePersistPssKb` | {'int': 929} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 929} |
| `desktopOtherPssKb` | {'int': 929} |
| `egressTunnelPssKb` | {'int': 929} |
| `execDaemonPrimaryPssKb` | {'int': 929} |
| `execDaemonWindowProcesses` | {'int': 929} |
| `execDaemonWindowPssKb` | {'int': 929} |
| `exitWatchPssKb` | {'int': 929} |
| `kind` | {'str': 929} |
| `memoryTuning` | {'bool': 929} |
| `memoryWatchPssKb` | {'int': 929} |
| `picomPssKb` | {'int': 929} |
| `playwrightServerPssKb` | {'int': 929} |
| `playwrightWorkerPssKb` | {'int': 929} |
| `sandHostPssKb` | {'int': 929} |
| `sessionSyncPssKb` | {'int': 929} |
| `storeFusePssKb` | {'int': 929} |
| `supervisorPssKb` | {'int': 929} |
| `systemdJournaldPssKb` | {'int': 929} |
| `systemdOtherPssKb` | {'int': 929} |
| `trustAnchorsPssKb` | {'int': 929} |
| `uaGovernorPssKb` | {'int': 929} |
| `unrecognizedNodeProcesses` | {'int': 929} |
| `unrecognizedNodePssKb` | {'int': 929} |
| `unrecognizedOtherPssKb` | {'int': 929} |
| `webBotAuthPssKb` | {'int': 929} |
| `websockifyPssKb` | {'int': 929} |
| `windowRouterPssKb` | {'int': 929} |
| `x11vncPssKb` | {'int': 929} |
| `xfcePanelPssKb` | {'int': 929} |
| `xfwm4PssKb` | {'int': 929} |
| `xvfbPssKb` | {'int': 929} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 187} |
| `kind` | {'str': 187} |
| `source` | {'str': 187} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=929 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
