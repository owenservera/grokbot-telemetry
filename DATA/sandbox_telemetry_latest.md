# sandbox_telemetry_parse — 2026-12-30 12:54:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3128937 lines=4436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2019 |
| `process_role_sample` | 2019 |
| `store_fuse_start` | 390 |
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
| `chromeBrowserPssKb` | {'int': 2019} |
| `chromeGpuPssKb` | {'int': 2019} |
| `chromeOtherPssKb` | {'int': 2019} |
| `chromeProcesses` | {'int': 2019} |
| `chromeProfiles` | {'int': 2019} |
| `chromeRendererMaxPssKb` | {'int': 2019} |
| `chromeRendererPssKb` | {'int': 2019} |
| `chromeRenderers` | {'int': 2019} |
| `chromeTabs` | {'int': 2019} |
| `chromeTabsProbedProfiles` | {'int': 2019} |
| `chromeUtilityPssKb` | {'int': 2019} |
| `desktopPssKb` | {'int': 2019} |
| `hostPssKb` | {'int': 2019} |
| `initMode` | {'str': 2019} |
| `kind` | {'str': 2019} |
| `memAvailableKb` | {'int': 2019} |
| `memTotalKb` | {'int': 2019} |
| `memoryTuning` | {'bool': 2019} |
| `otherPssKb` | {'int': 2019} |
| `processes` | {'int': 2019} |
| `pssFallbackProcesses` | {'int': 2019} |
| `pssShmemKb` | {'int': 2019} |
| `shmemKb` | {'int': 2019} |
| `systemdProcesses` | {'int': 2019} |
| `systemdPssKb` | {'int': 2019} |
| `tmpfsDevShmKb` | {'int': 2019} |
| `tmpfsOtherKb` | {'int': 2019} |
| `tmpfsRunKb` | {'int': 2019} |
| `tmpfsRunUserKb` | {'int': 2019} |
| `tmpfsTailnetKb` | {'int': 2019} |
| `tmpfsTotalUsedKb` | {'int': 2019} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2019} |
| `boundedLogPssKb` | {'int': 2019} |
| `boxNodeOtherPssKb` | {'int': 2019} |
| `boxSystemPssKb` | {'int': 2019} |
| `cookiePersistPssKb` | {'int': 2019} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2019} |
| `desktopOtherPssKb` | {'int': 2019} |
| `egressTunnelPssKb` | {'int': 2019} |
| `execDaemonPrimaryPssKb` | {'int': 2019} |
| `execDaemonWindowProcesses` | {'int': 2019} |
| `execDaemonWindowPssKb` | {'int': 2019} |
| `exitWatchPssKb` | {'int': 2019} |
| `kind` | {'str': 2019} |
| `memoryTuning` | {'bool': 2019} |
| `memoryWatchPssKb` | {'int': 2019} |
| `picomPssKb` | {'int': 2019} |
| `playwrightServerPssKb` | {'int': 2019} |
| `playwrightWorkerPssKb` | {'int': 2019} |
| `sandHostPssKb` | {'int': 2019} |
| `sessionSyncPssKb` | {'int': 2019} |
| `storeFusePssKb` | {'int': 2019} |
| `supervisorPssKb` | {'int': 2019} |
| `systemdJournaldPssKb` | {'int': 2019} |
| `systemdOtherPssKb` | {'int': 2019} |
| `trustAnchorsPssKb` | {'int': 2019} |
| `uaGovernorPssKb` | {'int': 2019} |
| `unrecognizedNodeProcesses` | {'int': 2019} |
| `unrecognizedNodePssKb` | {'int': 2019} |
| `unrecognizedOtherPssKb` | {'int': 2019} |
| `webBotAuthPssKb` | {'int': 2019} |
| `websockifyPssKb` | {'int': 2019} |
| `windowRouterPssKb` | {'int': 2019} |
| `x11vncPssKb` | {'int': 2019} |
| `xfcePanelPssKb` | {'int': 2019} |
| `xfwm4PssKb` | {'int': 2019} |
| `xvfbPssKb` | {'int': 2019} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 390} |
| `kind` | {'str': 390} |
| `source` | {'str': 390} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2019 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
