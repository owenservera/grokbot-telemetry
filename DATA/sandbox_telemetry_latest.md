# sandbox_telemetry_parse — 2026-12-28 22:54:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=581792 lines=836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 375 |
| `process_role_sample` | 375 |
| `store_fuse_start` | 78 |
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
| `chromeBrowserPssKb` | {'int': 375} |
| `chromeGpuPssKb` | {'int': 375} |
| `chromeOtherPssKb` | {'int': 375} |
| `chromeProcesses` | {'int': 375} |
| `chromeProfiles` | {'int': 375} |
| `chromeRendererMaxPssKb` | {'int': 375} |
| `chromeRendererPssKb` | {'int': 375} |
| `chromeRenderers` | {'int': 375} |
| `chromeTabs` | {'int': 375} |
| `chromeTabsProbedProfiles` | {'int': 375} |
| `chromeUtilityPssKb` | {'int': 375} |
| `desktopPssKb` | {'int': 375} |
| `hostPssKb` | {'int': 375} |
| `initMode` | {'str': 375} |
| `kind` | {'str': 375} |
| `memAvailableKb` | {'int': 375} |
| `memTotalKb` | {'int': 375} |
| `memoryTuning` | {'bool': 375} |
| `otherPssKb` | {'int': 375} |
| `processes` | {'int': 375} |
| `pssFallbackProcesses` | {'int': 375} |
| `pssShmemKb` | {'int': 375} |
| `shmemKb` | {'int': 375} |
| `systemdProcesses` | {'int': 375} |
| `systemdPssKb` | {'int': 375} |
| `tmpfsDevShmKb` | {'int': 375} |
| `tmpfsOtherKb` | {'int': 375} |
| `tmpfsRunKb` | {'int': 375} |
| `tmpfsRunUserKb` | {'int': 375} |
| `tmpfsTailnetKb` | {'int': 375} |
| `tmpfsTotalUsedKb` | {'int': 375} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 375} |
| `boundedLogPssKb` | {'int': 375} |
| `boxNodeOtherPssKb` | {'int': 375} |
| `boxSystemPssKb` | {'int': 375} |
| `cookiePersistPssKb` | {'int': 375} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 375} |
| `desktopOtherPssKb` | {'int': 375} |
| `egressTunnelPssKb` | {'int': 375} |
| `execDaemonPrimaryPssKb` | {'int': 375} |
| `execDaemonWindowProcesses` | {'int': 375} |
| `execDaemonWindowPssKb` | {'int': 375} |
| `exitWatchPssKb` | {'int': 375} |
| `kind` | {'str': 375} |
| `memoryTuning` | {'bool': 375} |
| `memoryWatchPssKb` | {'int': 375} |
| `picomPssKb` | {'int': 375} |
| `playwrightServerPssKb` | {'int': 375} |
| `playwrightWorkerPssKb` | {'int': 375} |
| `sandHostPssKb` | {'int': 375} |
| `sessionSyncPssKb` | {'int': 375} |
| `storeFusePssKb` | {'int': 375} |
| `supervisorPssKb` | {'int': 375} |
| `systemdJournaldPssKb` | {'int': 375} |
| `systemdOtherPssKb` | {'int': 375} |
| `trustAnchorsPssKb` | {'int': 375} |
| `uaGovernorPssKb` | {'int': 375} |
| `unrecognizedNodeProcesses` | {'int': 375} |
| `unrecognizedNodePssKb` | {'int': 375} |
| `unrecognizedOtherPssKb` | {'int': 375} |
| `webBotAuthPssKb` | {'int': 375} |
| `websockifyPssKb` | {'int': 375} |
| `windowRouterPssKb` | {'int': 375} |
| `x11vncPssKb` | {'int': 375} |
| `xfcePanelPssKb` | {'int': 375} |
| `xfwm4PssKb` | {'int': 375} |
| `xvfbPssKb` | {'int': 375} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 78} |
| `kind` | {'str': 78} |
| `source` | {'str': 78} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=375 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
