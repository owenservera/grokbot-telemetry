# sandbox_telemetry_parse — 2026-12-30 13:02:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3133686 lines=4446
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2023 |
| `process_role_sample` | 2023 |
| `store_fuse_start` | 392 |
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
| `chromeBrowserPssKb` | {'int': 2023} |
| `chromeGpuPssKb` | {'int': 2023} |
| `chromeOtherPssKb` | {'int': 2023} |
| `chromeProcesses` | {'int': 2023} |
| `chromeProfiles` | {'int': 2023} |
| `chromeRendererMaxPssKb` | {'int': 2023} |
| `chromeRendererPssKb` | {'int': 2023} |
| `chromeRenderers` | {'int': 2023} |
| `chromeTabs` | {'int': 2023} |
| `chromeTabsProbedProfiles` | {'int': 2023} |
| `chromeUtilityPssKb` | {'int': 2023} |
| `desktopPssKb` | {'int': 2023} |
| `hostPssKb` | {'int': 2023} |
| `initMode` | {'str': 2023} |
| `kind` | {'str': 2023} |
| `memAvailableKb` | {'int': 2023} |
| `memTotalKb` | {'int': 2023} |
| `memoryTuning` | {'bool': 2023} |
| `otherPssKb` | {'int': 2023} |
| `processes` | {'int': 2023} |
| `pssFallbackProcesses` | {'int': 2023} |
| `pssShmemKb` | {'int': 2023} |
| `shmemKb` | {'int': 2023} |
| `systemdProcesses` | {'int': 2023} |
| `systemdPssKb` | {'int': 2023} |
| `tmpfsDevShmKb` | {'int': 2023} |
| `tmpfsOtherKb` | {'int': 2023} |
| `tmpfsRunKb` | {'int': 2023} |
| `tmpfsRunUserKb` | {'int': 2023} |
| `tmpfsTailnetKb` | {'int': 2023} |
| `tmpfsTotalUsedKb` | {'int': 2023} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2023} |
| `boundedLogPssKb` | {'int': 2023} |
| `boxNodeOtherPssKb` | {'int': 2023} |
| `boxSystemPssKb` | {'int': 2023} |
| `cookiePersistPssKb` | {'int': 2023} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2023} |
| `desktopOtherPssKb` | {'int': 2023} |
| `egressTunnelPssKb` | {'int': 2023} |
| `execDaemonPrimaryPssKb` | {'int': 2023} |
| `execDaemonWindowProcesses` | {'int': 2023} |
| `execDaemonWindowPssKb` | {'int': 2023} |
| `exitWatchPssKb` | {'int': 2023} |
| `kind` | {'str': 2023} |
| `memoryTuning` | {'bool': 2023} |
| `memoryWatchPssKb` | {'int': 2023} |
| `picomPssKb` | {'int': 2023} |
| `playwrightServerPssKb` | {'int': 2023} |
| `playwrightWorkerPssKb` | {'int': 2023} |
| `sandHostPssKb` | {'int': 2023} |
| `sessionSyncPssKb` | {'int': 2023} |
| `storeFusePssKb` | {'int': 2023} |
| `supervisorPssKb` | {'int': 2023} |
| `systemdJournaldPssKb` | {'int': 2023} |
| `systemdOtherPssKb` | {'int': 2023} |
| `trustAnchorsPssKb` | {'int': 2023} |
| `uaGovernorPssKb` | {'int': 2023} |
| `unrecognizedNodeProcesses` | {'int': 2023} |
| `unrecognizedNodePssKb` | {'int': 2023} |
| `unrecognizedOtherPssKb` | {'int': 2023} |
| `webBotAuthPssKb` | {'int': 2023} |
| `websockifyPssKb` | {'int': 2023} |
| `windowRouterPssKb` | {'int': 2023} |
| `x11vncPssKb` | {'int': 2023} |
| `xfcePanelPssKb` | {'int': 2023} |
| `xfwm4PssKb` | {'int': 2023} |
| `xvfbPssKb` | {'int': 2023} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 392} |
| `kind` | {'str': 392} |
| `source` | {'str': 392} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2023 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
