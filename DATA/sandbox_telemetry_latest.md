# sandbox_telemetry_parse — 2026-12-28 22:31:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=550886 lines=793
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 355 |
| `process_role_sample` | 355 |
| `store_fuse_start` | 75 |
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
| `chromeBrowserPssKb` | {'int': 355} |
| `chromeGpuPssKb` | {'int': 355} |
| `chromeOtherPssKb` | {'int': 355} |
| `chromeProcesses` | {'int': 355} |
| `chromeProfiles` | {'int': 355} |
| `chromeRendererMaxPssKb` | {'int': 355} |
| `chromeRendererPssKb` | {'int': 355} |
| `chromeRenderers` | {'int': 355} |
| `chromeTabs` | {'int': 355} |
| `chromeTabsProbedProfiles` | {'int': 355} |
| `chromeUtilityPssKb` | {'int': 355} |
| `desktopPssKb` | {'int': 355} |
| `hostPssKb` | {'int': 355} |
| `initMode` | {'str': 355} |
| `kind` | {'str': 355} |
| `memAvailableKb` | {'int': 355} |
| `memTotalKb` | {'int': 355} |
| `memoryTuning` | {'bool': 355} |
| `otherPssKb` | {'int': 355} |
| `processes` | {'int': 355} |
| `pssFallbackProcesses` | {'int': 355} |
| `pssShmemKb` | {'int': 355} |
| `shmemKb` | {'int': 355} |
| `systemdProcesses` | {'int': 355} |
| `systemdPssKb` | {'int': 355} |
| `tmpfsDevShmKb` | {'int': 355} |
| `tmpfsOtherKb` | {'int': 355} |
| `tmpfsRunKb` | {'int': 355} |
| `tmpfsRunUserKb` | {'int': 355} |
| `tmpfsTailnetKb` | {'int': 355} |
| `tmpfsTotalUsedKb` | {'int': 355} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 355} |
| `boundedLogPssKb` | {'int': 355} |
| `boxNodeOtherPssKb` | {'int': 355} |
| `boxSystemPssKb` | {'int': 355} |
| `cookiePersistPssKb` | {'int': 355} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 355} |
| `desktopOtherPssKb` | {'int': 355} |
| `egressTunnelPssKb` | {'int': 355} |
| `execDaemonPrimaryPssKb` | {'int': 355} |
| `execDaemonWindowProcesses` | {'int': 355} |
| `execDaemonWindowPssKb` | {'int': 355} |
| `exitWatchPssKb` | {'int': 355} |
| `kind` | {'str': 355} |
| `memoryTuning` | {'bool': 355} |
| `memoryWatchPssKb` | {'int': 355} |
| `picomPssKb` | {'int': 355} |
| `playwrightServerPssKb` | {'int': 355} |
| `playwrightWorkerPssKb` | {'int': 355} |
| `sandHostPssKb` | {'int': 355} |
| `sessionSyncPssKb` | {'int': 355} |
| `storeFusePssKb` | {'int': 355} |
| `supervisorPssKb` | {'int': 355} |
| `systemdJournaldPssKb` | {'int': 355} |
| `systemdOtherPssKb` | {'int': 355} |
| `trustAnchorsPssKb` | {'int': 355} |
| `uaGovernorPssKb` | {'int': 355} |
| `unrecognizedNodeProcesses` | {'int': 355} |
| `unrecognizedNodePssKb` | {'int': 355} |
| `unrecognizedOtherPssKb` | {'int': 355} |
| `webBotAuthPssKb` | {'int': 355} |
| `websockifyPssKb` | {'int': 355} |
| `windowRouterPssKb` | {'int': 355} |
| `x11vncPssKb` | {'int': 355} |
| `xfcePanelPssKb` | {'int': 355} |
| `xfwm4PssKb` | {'int': 355} |
| `xvfbPssKb` | {'int': 355} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 75} |
| `kind` | {'str': 75} |
| `source` | {'str': 75} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=355 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
