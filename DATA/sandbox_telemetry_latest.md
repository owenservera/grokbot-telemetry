# sandbox_telemetry_parse — 2026-12-28 14:43:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=34523 lines=53
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 22 |
| `process_role_sample` | 22 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |
| `store_fuse_start` | 1 |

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
| `chromeBrowserPssKb` | {'int': 22} |
| `chromeGpuPssKb` | {'int': 22} |
| `chromeOtherPssKb` | {'int': 22} |
| `chromeProcesses` | {'int': 22} |
| `chromeProfiles` | {'int': 22} |
| `chromeRendererMaxPssKb` | {'int': 22} |
| `chromeRendererPssKb` | {'int': 22} |
| `chromeRenderers` | {'int': 22} |
| `chromeTabs` | {'int': 22} |
| `chromeTabsProbedProfiles` | {'int': 22} |
| `chromeUtilityPssKb` | {'int': 22} |
| `desktopPssKb` | {'int': 22} |
| `hostPssKb` | {'int': 22} |
| `initMode` | {'str': 22} |
| `kind` | {'str': 22} |
| `memAvailableKb` | {'int': 22} |
| `memTotalKb` | {'int': 22} |
| `memoryTuning` | {'bool': 22} |
| `otherPssKb` | {'int': 22} |
| `processes` | {'int': 22} |
| `pssFallbackProcesses` | {'int': 22} |
| `pssShmemKb` | {'int': 22} |
| `shmemKb` | {'int': 22} |
| `systemdProcesses` | {'int': 22} |
| `systemdPssKb` | {'int': 22} |
| `tmpfsDevShmKb` | {'int': 22} |
| `tmpfsOtherKb` | {'int': 22} |
| `tmpfsRunKb` | {'int': 22} |
| `tmpfsRunUserKb` | {'int': 22} |
| `tmpfsTailnetKb` | {'int': 22} |
| `tmpfsTotalUsedKb` | {'int': 22} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 22} |
| `boundedLogPssKb` | {'int': 22} |
| `boxNodeOtherPssKb` | {'int': 22} |
| `boxSystemPssKb` | {'int': 22} |
| `cookiePersistPssKb` | {'int': 22} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 22} |
| `desktopOtherPssKb` | {'int': 22} |
| `egressTunnelPssKb` | {'int': 22} |
| `execDaemonPrimaryPssKb` | {'int': 22} |
| `execDaemonWindowProcesses` | {'int': 22} |
| `execDaemonWindowPssKb` | {'int': 22} |
| `exitWatchPssKb` | {'int': 22} |
| `kind` | {'str': 22} |
| `memoryTuning` | {'bool': 22} |
| `memoryWatchPssKb` | {'int': 22} |
| `picomPssKb` | {'int': 22} |
| `playwrightServerPssKb` | {'int': 22} |
| `playwrightWorkerPssKb` | {'int': 22} |
| `sandHostPssKb` | {'int': 22} |
| `sessionSyncPssKb` | {'int': 22} |
| `storeFusePssKb` | {'int': 22} |
| `supervisorPssKb` | {'int': 22} |
| `systemdJournaldPssKb` | {'int': 22} |
| `systemdOtherPssKb` | {'int': 22} |
| `trustAnchorsPssKb` | {'int': 22} |
| `uaGovernorPssKb` | {'int': 22} |
| `unrecognizedNodeProcesses` | {'int': 22} |
| `unrecognizedNodePssKb` | {'int': 22} |
| `unrecognizedOtherPssKb` | {'int': 22} |
| `webBotAuthPssKb` | {'int': 22} |
| `websockifyPssKb` | {'int': 22} |
| `windowRouterPssKb` | {'int': 22} |
| `x11vncPssKb` | {'int': 22} |
| `xfcePanelPssKb` | {'int': 22} |
| `xfwm4PssKb` | {'int': 22} |
| `xvfbPssKb` | {'int': 22} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=22 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
