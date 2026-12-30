# sandbox_telemetry_parse — 2026-12-30 18:18:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3467255 lines=4926
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2238 |
| `process_role_sample` | 2238 |
| `store_fuse_start` | 442 |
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
| `chromeBrowserPssKb` | {'int': 2238} |
| `chromeGpuPssKb` | {'int': 2238} |
| `chromeOtherPssKb` | {'int': 2238} |
| `chromeProcesses` | {'int': 2238} |
| `chromeProfiles` | {'int': 2238} |
| `chromeRendererMaxPssKb` | {'int': 2238} |
| `chromeRendererPssKb` | {'int': 2238} |
| `chromeRenderers` | {'int': 2238} |
| `chromeTabs` | {'int': 2238} |
| `chromeTabsProbedProfiles` | {'int': 2238} |
| `chromeUtilityPssKb` | {'int': 2238} |
| `desktopPssKb` | {'int': 2238} |
| `hostPssKb` | {'int': 2238} |
| `initMode` | {'str': 2238} |
| `kind` | {'str': 2238} |
| `memAvailableKb` | {'int': 2238} |
| `memTotalKb` | {'int': 2238} |
| `memoryTuning` | {'bool': 2238} |
| `otherPssKb` | {'int': 2238} |
| `processes` | {'int': 2238} |
| `pssFallbackProcesses` | {'int': 2238} |
| `pssShmemKb` | {'int': 2238} |
| `shmemKb` | {'int': 2238} |
| `systemdProcesses` | {'int': 2238} |
| `systemdPssKb` | {'int': 2238} |
| `tmpfsDevShmKb` | {'int': 2238} |
| `tmpfsOtherKb` | {'int': 2238} |
| `tmpfsRunKb` | {'int': 2238} |
| `tmpfsRunUserKb` | {'int': 2238} |
| `tmpfsTailnetKb` | {'int': 2238} |
| `tmpfsTotalUsedKb` | {'int': 2238} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2238} |
| `boundedLogPssKb` | {'int': 2238} |
| `boxNodeOtherPssKb` | {'int': 2238} |
| `boxSystemPssKb` | {'int': 2238} |
| `cookiePersistPssKb` | {'int': 2238} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2238} |
| `desktopOtherPssKb` | {'int': 2238} |
| `egressTunnelPssKb` | {'int': 2238} |
| `execDaemonPrimaryPssKb` | {'int': 2238} |
| `execDaemonWindowProcesses` | {'int': 2238} |
| `execDaemonWindowPssKb` | {'int': 2238} |
| `exitWatchPssKb` | {'int': 2238} |
| `kind` | {'str': 2238} |
| `memoryTuning` | {'bool': 2238} |
| `memoryWatchPssKb` | {'int': 2238} |
| `picomPssKb` | {'int': 2238} |
| `playwrightServerPssKb` | {'int': 2238} |
| `playwrightWorkerPssKb` | {'int': 2238} |
| `sandHostPssKb` | {'int': 2238} |
| `sessionSyncPssKb` | {'int': 2238} |
| `storeFusePssKb` | {'int': 2238} |
| `supervisorPssKb` | {'int': 2238} |
| `systemdJournaldPssKb` | {'int': 2238} |
| `systemdOtherPssKb` | {'int': 2238} |
| `trustAnchorsPssKb` | {'int': 2238} |
| `uaGovernorPssKb` | {'int': 2238} |
| `unrecognizedNodeProcesses` | {'int': 2238} |
| `unrecognizedNodePssKb` | {'int': 2238} |
| `unrecognizedOtherPssKb` | {'int': 2238} |
| `webBotAuthPssKb` | {'int': 2238} |
| `websockifyPssKb` | {'int': 2238} |
| `windowRouterPssKb` | {'int': 2238} |
| `x11vncPssKb` | {'int': 2238} |
| `xfcePanelPssKb` | {'int': 2238} |
| `xfwm4PssKb` | {'int': 2238} |
| `xvfbPssKb` | {'int': 2238} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 442} |
| `kind` | {'str': 442} |
| `source` | {'str': 442} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2238 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
