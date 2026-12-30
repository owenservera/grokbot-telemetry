# sandbox_telemetry_parse — 2026-12-30 13:48:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3180309 lines=4514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2053 |
| `process_role_sample` | 2053 |
| `store_fuse_start` | 400 |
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
| `chromeBrowserPssKb` | {'int': 2053} |
| `chromeGpuPssKb` | {'int': 2053} |
| `chromeOtherPssKb` | {'int': 2053} |
| `chromeProcesses` | {'int': 2053} |
| `chromeProfiles` | {'int': 2053} |
| `chromeRendererMaxPssKb` | {'int': 2053} |
| `chromeRendererPssKb` | {'int': 2053} |
| `chromeRenderers` | {'int': 2053} |
| `chromeTabs` | {'int': 2053} |
| `chromeTabsProbedProfiles` | {'int': 2053} |
| `chromeUtilityPssKb` | {'int': 2053} |
| `desktopPssKb` | {'int': 2053} |
| `hostPssKb` | {'int': 2053} |
| `initMode` | {'str': 2053} |
| `kind` | {'str': 2053} |
| `memAvailableKb` | {'int': 2053} |
| `memTotalKb` | {'int': 2053} |
| `memoryTuning` | {'bool': 2053} |
| `otherPssKb` | {'int': 2053} |
| `processes` | {'int': 2053} |
| `pssFallbackProcesses` | {'int': 2053} |
| `pssShmemKb` | {'int': 2053} |
| `shmemKb` | {'int': 2053} |
| `systemdProcesses` | {'int': 2053} |
| `systemdPssKb` | {'int': 2053} |
| `tmpfsDevShmKb` | {'int': 2053} |
| `tmpfsOtherKb` | {'int': 2053} |
| `tmpfsRunKb` | {'int': 2053} |
| `tmpfsRunUserKb` | {'int': 2053} |
| `tmpfsTailnetKb` | {'int': 2053} |
| `tmpfsTotalUsedKb` | {'int': 2053} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2053} |
| `boundedLogPssKb` | {'int': 2053} |
| `boxNodeOtherPssKb` | {'int': 2053} |
| `boxSystemPssKb` | {'int': 2053} |
| `cookiePersistPssKb` | {'int': 2053} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2053} |
| `desktopOtherPssKb` | {'int': 2053} |
| `egressTunnelPssKb` | {'int': 2053} |
| `execDaemonPrimaryPssKb` | {'int': 2053} |
| `execDaemonWindowProcesses` | {'int': 2053} |
| `execDaemonWindowPssKb` | {'int': 2053} |
| `exitWatchPssKb` | {'int': 2053} |
| `kind` | {'str': 2053} |
| `memoryTuning` | {'bool': 2053} |
| `memoryWatchPssKb` | {'int': 2053} |
| `picomPssKb` | {'int': 2053} |
| `playwrightServerPssKb` | {'int': 2053} |
| `playwrightWorkerPssKb` | {'int': 2053} |
| `sandHostPssKb` | {'int': 2053} |
| `sessionSyncPssKb` | {'int': 2053} |
| `storeFusePssKb` | {'int': 2053} |
| `supervisorPssKb` | {'int': 2053} |
| `systemdJournaldPssKb` | {'int': 2053} |
| `systemdOtherPssKb` | {'int': 2053} |
| `trustAnchorsPssKb` | {'int': 2053} |
| `uaGovernorPssKb` | {'int': 2053} |
| `unrecognizedNodeProcesses` | {'int': 2053} |
| `unrecognizedNodePssKb` | {'int': 2053} |
| `unrecognizedOtherPssKb` | {'int': 2053} |
| `webBotAuthPssKb` | {'int': 2053} |
| `websockifyPssKb` | {'int': 2053} |
| `windowRouterPssKb` | {'int': 2053} |
| `x11vncPssKb` | {'int': 2053} |
| `xfcePanelPssKb` | {'int': 2053} |
| `xfwm4PssKb` | {'int': 2053} |
| `xvfbPssKb` | {'int': 2053} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 400} |
| `kind` | {'str': 400} |
| `source` | {'str': 400} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2053 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
