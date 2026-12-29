# sandbox_telemetry_parse — 2026-12-29 13:11:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1536042 lines=2190
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 991 |
| `process_role_sample` | 991 |
| `store_fuse_start` | 200 |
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
| `chromeBrowserPssKb` | {'int': 991} |
| `chromeGpuPssKb` | {'int': 991} |
| `chromeOtherPssKb` | {'int': 991} |
| `chromeProcesses` | {'int': 991} |
| `chromeProfiles` | {'int': 991} |
| `chromeRendererMaxPssKb` | {'int': 991} |
| `chromeRendererPssKb` | {'int': 991} |
| `chromeRenderers` | {'int': 991} |
| `chromeTabs` | {'int': 991} |
| `chromeTabsProbedProfiles` | {'int': 991} |
| `chromeUtilityPssKb` | {'int': 991} |
| `desktopPssKb` | {'int': 991} |
| `hostPssKb` | {'int': 991} |
| `initMode` | {'str': 991} |
| `kind` | {'str': 991} |
| `memAvailableKb` | {'int': 991} |
| `memTotalKb` | {'int': 991} |
| `memoryTuning` | {'bool': 991} |
| `otherPssKb` | {'int': 991} |
| `processes` | {'int': 991} |
| `pssFallbackProcesses` | {'int': 991} |
| `pssShmemKb` | {'int': 991} |
| `shmemKb` | {'int': 991} |
| `systemdProcesses` | {'int': 991} |
| `systemdPssKb` | {'int': 991} |
| `tmpfsDevShmKb` | {'int': 991} |
| `tmpfsOtherKb` | {'int': 991} |
| `tmpfsRunKb` | {'int': 991} |
| `tmpfsRunUserKb` | {'int': 991} |
| `tmpfsTailnetKb` | {'int': 991} |
| `tmpfsTotalUsedKb` | {'int': 991} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 991} |
| `boundedLogPssKb` | {'int': 991} |
| `boxNodeOtherPssKb` | {'int': 991} |
| `boxSystemPssKb` | {'int': 991} |
| `cookiePersistPssKb` | {'int': 991} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 991} |
| `desktopOtherPssKb` | {'int': 991} |
| `egressTunnelPssKb` | {'int': 991} |
| `execDaemonPrimaryPssKb` | {'int': 991} |
| `execDaemonWindowProcesses` | {'int': 991} |
| `execDaemonWindowPssKb` | {'int': 991} |
| `exitWatchPssKb` | {'int': 991} |
| `kind` | {'str': 991} |
| `memoryTuning` | {'bool': 991} |
| `memoryWatchPssKb` | {'int': 991} |
| `picomPssKb` | {'int': 991} |
| `playwrightServerPssKb` | {'int': 991} |
| `playwrightWorkerPssKb` | {'int': 991} |
| `sandHostPssKb` | {'int': 991} |
| `sessionSyncPssKb` | {'int': 991} |
| `storeFusePssKb` | {'int': 991} |
| `supervisorPssKb` | {'int': 991} |
| `systemdJournaldPssKb` | {'int': 991} |
| `systemdOtherPssKb` | {'int': 991} |
| `trustAnchorsPssKb` | {'int': 991} |
| `uaGovernorPssKb` | {'int': 991} |
| `unrecognizedNodeProcesses` | {'int': 991} |
| `unrecognizedNodePssKb` | {'int': 991} |
| `unrecognizedOtherPssKb` | {'int': 991} |
| `webBotAuthPssKb` | {'int': 991} |
| `websockifyPssKb` | {'int': 991} |
| `windowRouterPssKb` | {'int': 991} |
| `x11vncPssKb` | {'int': 991} |
| `xfcePanelPssKb` | {'int': 991} |
| `xfwm4PssKb` | {'int': 991} |
| `xvfbPssKb` | {'int': 991} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 200} |
| `kind` | {'str': 200} |
| `source` | {'str': 200} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=991 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
