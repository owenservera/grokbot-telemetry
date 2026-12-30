# sandbox_telemetry_parse — 2026-12-30 10:44:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2983465 lines=4234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1926 |
| `process_role_sample` | 1926 |
| `store_fuse_start` | 374 |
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
| `chromeBrowserPssKb` | {'int': 1926} |
| `chromeGpuPssKb` | {'int': 1926} |
| `chromeOtherPssKb` | {'int': 1926} |
| `chromeProcesses` | {'int': 1926} |
| `chromeProfiles` | {'int': 1926} |
| `chromeRendererMaxPssKb` | {'int': 1926} |
| `chromeRendererPssKb` | {'int': 1926} |
| `chromeRenderers` | {'int': 1926} |
| `chromeTabs` | {'int': 1926} |
| `chromeTabsProbedProfiles` | {'int': 1926} |
| `chromeUtilityPssKb` | {'int': 1926} |
| `desktopPssKb` | {'int': 1926} |
| `hostPssKb` | {'int': 1926} |
| `initMode` | {'str': 1926} |
| `kind` | {'str': 1926} |
| `memAvailableKb` | {'int': 1926} |
| `memTotalKb` | {'int': 1926} |
| `memoryTuning` | {'bool': 1926} |
| `otherPssKb` | {'int': 1926} |
| `processes` | {'int': 1926} |
| `pssFallbackProcesses` | {'int': 1926} |
| `pssShmemKb` | {'int': 1926} |
| `shmemKb` | {'int': 1926} |
| `systemdProcesses` | {'int': 1926} |
| `systemdPssKb` | {'int': 1926} |
| `tmpfsDevShmKb` | {'int': 1926} |
| `tmpfsOtherKb` | {'int': 1926} |
| `tmpfsRunKb` | {'int': 1926} |
| `tmpfsRunUserKb` | {'int': 1926} |
| `tmpfsTailnetKb` | {'int': 1926} |
| `tmpfsTotalUsedKb` | {'int': 1926} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1926} |
| `boundedLogPssKb` | {'int': 1926} |
| `boxNodeOtherPssKb` | {'int': 1926} |
| `boxSystemPssKb` | {'int': 1926} |
| `cookiePersistPssKb` | {'int': 1926} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1926} |
| `desktopOtherPssKb` | {'int': 1926} |
| `egressTunnelPssKb` | {'int': 1926} |
| `execDaemonPrimaryPssKb` | {'int': 1926} |
| `execDaemonWindowProcesses` | {'int': 1926} |
| `execDaemonWindowPssKb` | {'int': 1926} |
| `exitWatchPssKb` | {'int': 1926} |
| `kind` | {'str': 1926} |
| `memoryTuning` | {'bool': 1926} |
| `memoryWatchPssKb` | {'int': 1926} |
| `picomPssKb` | {'int': 1926} |
| `playwrightServerPssKb` | {'int': 1926} |
| `playwrightWorkerPssKb` | {'int': 1926} |
| `sandHostPssKb` | {'int': 1926} |
| `sessionSyncPssKb` | {'int': 1926} |
| `storeFusePssKb` | {'int': 1926} |
| `supervisorPssKb` | {'int': 1926} |
| `systemdJournaldPssKb` | {'int': 1926} |
| `systemdOtherPssKb` | {'int': 1926} |
| `trustAnchorsPssKb` | {'int': 1926} |
| `uaGovernorPssKb` | {'int': 1926} |
| `unrecognizedNodeProcesses` | {'int': 1926} |
| `unrecognizedNodePssKb` | {'int': 1926} |
| `unrecognizedOtherPssKb` | {'int': 1926} |
| `webBotAuthPssKb` | {'int': 1926} |
| `websockifyPssKb` | {'int': 1926} |
| `windowRouterPssKb` | {'int': 1926} |
| `x11vncPssKb` | {'int': 1926} |
| `xfcePanelPssKb` | {'int': 1926} |
| `xfwm4PssKb` | {'int': 1926} |
| `xvfbPssKb` | {'int': 1926} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 374} |
| `kind` | {'str': 374} |
| `source` | {'str': 374} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1926 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
