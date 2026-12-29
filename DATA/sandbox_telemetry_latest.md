# sandbox_telemetry_parse — 2026-12-29 11:42:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1441547 lines=2055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 930 |
| `process_role_sample` | 930 |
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
| `chromeBrowserPssKb` | {'int': 930} |
| `chromeGpuPssKb` | {'int': 930} |
| `chromeOtherPssKb` | {'int': 930} |
| `chromeProcesses` | {'int': 930} |
| `chromeProfiles` | {'int': 930} |
| `chromeRendererMaxPssKb` | {'int': 930} |
| `chromeRendererPssKb` | {'int': 930} |
| `chromeRenderers` | {'int': 930} |
| `chromeTabs` | {'int': 930} |
| `chromeTabsProbedProfiles` | {'int': 930} |
| `chromeUtilityPssKb` | {'int': 930} |
| `desktopPssKb` | {'int': 930} |
| `hostPssKb` | {'int': 930} |
| `initMode` | {'str': 930} |
| `kind` | {'str': 930} |
| `memAvailableKb` | {'int': 930} |
| `memTotalKb` | {'int': 930} |
| `memoryTuning` | {'bool': 930} |
| `otherPssKb` | {'int': 930} |
| `processes` | {'int': 930} |
| `pssFallbackProcesses` | {'int': 930} |
| `pssShmemKb` | {'int': 930} |
| `shmemKb` | {'int': 930} |
| `systemdProcesses` | {'int': 930} |
| `systemdPssKb` | {'int': 930} |
| `tmpfsDevShmKb` | {'int': 930} |
| `tmpfsOtherKb` | {'int': 930} |
| `tmpfsRunKb` | {'int': 930} |
| `tmpfsRunUserKb` | {'int': 930} |
| `tmpfsTailnetKb` | {'int': 930} |
| `tmpfsTotalUsedKb` | {'int': 930} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 930} |
| `boundedLogPssKb` | {'int': 930} |
| `boxNodeOtherPssKb` | {'int': 930} |
| `boxSystemPssKb` | {'int': 930} |
| `cookiePersistPssKb` | {'int': 930} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 930} |
| `desktopOtherPssKb` | {'int': 930} |
| `egressTunnelPssKb` | {'int': 930} |
| `execDaemonPrimaryPssKb` | {'int': 930} |
| `execDaemonWindowProcesses` | {'int': 930} |
| `execDaemonWindowPssKb` | {'int': 930} |
| `exitWatchPssKb` | {'int': 930} |
| `kind` | {'str': 930} |
| `memoryTuning` | {'bool': 930} |
| `memoryWatchPssKb` | {'int': 930} |
| `picomPssKb` | {'int': 930} |
| `playwrightServerPssKb` | {'int': 930} |
| `playwrightWorkerPssKb` | {'int': 930} |
| `sandHostPssKb` | {'int': 930} |
| `sessionSyncPssKb` | {'int': 930} |
| `storeFusePssKb` | {'int': 930} |
| `supervisorPssKb` | {'int': 930} |
| `systemdJournaldPssKb` | {'int': 930} |
| `systemdOtherPssKb` | {'int': 930} |
| `trustAnchorsPssKb` | {'int': 930} |
| `uaGovernorPssKb` | {'int': 930} |
| `unrecognizedNodeProcesses` | {'int': 930} |
| `unrecognizedNodePssKb` | {'int': 930} |
| `unrecognizedOtherPssKb` | {'int': 930} |
| `webBotAuthPssKb` | {'int': 930} |
| `websockifyPssKb` | {'int': 930} |
| `windowRouterPssKb` | {'int': 930} |
| `x11vncPssKb` | {'int': 930} |
| `xfcePanelPssKb` | {'int': 930} |
| `xfwm4PssKb` | {'int': 930} |
| `xvfbPssKb` | {'int': 930} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 187} |
| `kind` | {'str': 187} |
| `source` | {'str': 187} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=930 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
