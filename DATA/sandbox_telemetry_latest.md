# sandbox_telemetry_parse — 2026-12-28 14:22:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2215 lines=11
## kind counts
| kind | count |
|------|------:|
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |
| `memory_sample` | 1 |
| `process_role_sample` | 1 |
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
| `chromeBrowserPssKb` | {'int': 1} |
| `chromeGpuPssKb` | {'int': 1} |
| `chromeOtherPssKb` | {'int': 1} |
| `chromeProcesses` | {'int': 1} |
| `chromeProfiles` | {'int': 1} |
| `chromeRendererMaxPssKb` | {'int': 1} |
| `chromeRendererPssKb` | {'int': 1} |
| `chromeRenderers` | {'int': 1} |
| `chromeTabs` | {'int': 1} |
| `chromeTabsProbedProfiles` | {'int': 1} |
| `chromeUtilityPssKb` | {'int': 1} |
| `desktopPssKb` | {'int': 1} |
| `hostPssKb` | {'int': 1} |
| `initMode` | {'str': 1} |
| `kind` | {'str': 1} |
| `memAvailableKb` | {'int': 1} |
| `memTotalKb` | {'int': 1} |
| `memoryTuning` | {'bool': 1} |
| `otherPssKb` | {'int': 1} |
| `processes` | {'int': 1} |
| `pssFallbackProcesses` | {'int': 1} |
| `pssShmemKb` | {'int': 1} |
| `shmemKb` | {'int': 1} |
| `systemdProcesses` | {'int': 1} |
| `systemdPssKb` | {'int': 1} |
| `tmpfsDevShmKb` | {'int': 1} |
| `tmpfsOtherKb` | {'int': 1} |
| `tmpfsRunKb` | {'int': 1} |
| `tmpfsRunUserKb` | {'int': 1} |
| `tmpfsTailnetKb` | {'int': 1} |
| `tmpfsTotalUsedKb` | {'int': 1} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1} |
| `boundedLogPssKb` | {'int': 1} |
| `boxNodeOtherPssKb` | {'int': 1} |
| `boxSystemPssKb` | {'int': 1} |
| `cookiePersistPssKb` | {'int': 1} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1} |
| `desktopOtherPssKb` | {'int': 1} |
| `egressTunnelPssKb` | {'int': 1} |
| `execDaemonPrimaryPssKb` | {'int': 1} |
| `execDaemonWindowProcesses` | {'int': 1} |
| `execDaemonWindowPssKb` | {'int': 1} |
| `exitWatchPssKb` | {'int': 1} |
| `kind` | {'str': 1} |
| `memoryTuning` | {'bool': 1} |
| `memoryWatchPssKb` | {'int': 1} |
| `picomPssKb` | {'int': 1} |
| `playwrightServerPssKb` | {'int': 1} |
| `playwrightWorkerPssKb` | {'int': 1} |
| `sandHostPssKb` | {'int': 1} |
| `sessionSyncPssKb` | {'int': 1} |
| `storeFusePssKb` | {'int': 1} |
| `supervisorPssKb` | {'int': 1} |
| `systemdJournaldPssKb` | {'int': 1} |
| `systemdOtherPssKb` | {'int': 1} |
| `trustAnchorsPssKb` | {'int': 1} |
| `uaGovernorPssKb` | {'int': 1} |
| `unrecognizedNodeProcesses` | {'int': 1} |
| `unrecognizedNodePssKb` | {'int': 1} |
| `unrecognizedOtherPssKb` | {'int': 1} |
| `webBotAuthPssKb` | {'int': 1} |
| `websockifyPssKb` | {'int': 1} |
| `windowRouterPssKb` | {'int': 1} |
| `x11vncPssKb` | {'int': 1} |
| `xfcePanelPssKb` | {'int': 1} |
| `xfwm4PssKb` | {'int': 1} |
| `xvfbPssKb` | {'int': 1} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
