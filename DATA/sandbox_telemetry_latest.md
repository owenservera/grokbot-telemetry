# sandbox_telemetry_parse — 2026-12-31 05:38:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4208610 lines=5988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2716 |
| `process_role_sample` | 2716 |
| `store_fuse_start` | 544 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2716} |
| `chromeGpuPssKb` | {'int': 2716} |
| `chromeOtherPssKb` | {'int': 2716} |
| `chromeProcesses` | {'int': 2716} |
| `chromeProfiles` | {'int': 2716} |
| `chromeRendererMaxPssKb` | {'int': 2716} |
| `chromeRendererPssKb` | {'int': 2716} |
| `chromeRenderers` | {'int': 2716} |
| `chromeTabs` | {'int': 2716} |
| `chromeTabsProbedProfiles` | {'int': 2716} |
| `chromeUtilityPssKb` | {'int': 2716} |
| `desktopPssKb` | {'int': 2716} |
| `hostPssKb` | {'int': 2716} |
| `initMode` | {'str': 2716} |
| `kind` | {'str': 2716} |
| `memAvailableKb` | {'int': 2716} |
| `memTotalKb` | {'int': 2716} |
| `memoryTuning` | {'bool': 2716} |
| `otherPssKb` | {'int': 2716} |
| `processes` | {'int': 2716} |
| `pssFallbackProcesses` | {'int': 2716} |
| `pssShmemKb` | {'int': 2716} |
| `shmemKb` | {'int': 2716} |
| `systemdProcesses` | {'int': 2716} |
| `systemdPssKb` | {'int': 2716} |
| `tmpfsDevShmKb` | {'int': 2716} |
| `tmpfsOtherKb` | {'int': 2716} |
| `tmpfsRunKb` | {'int': 2716} |
| `tmpfsRunUserKb` | {'int': 2716} |
| `tmpfsTailnetKb` | {'int': 2716} |
| `tmpfsTotalUsedKb` | {'int': 2716} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2716} |
| `boundedLogPssKb` | {'int': 2716} |
| `boxNodeOtherPssKb` | {'int': 2716} |
| `boxSystemPssKb` | {'int': 2716} |
| `cookiePersistPssKb` | {'int': 2716} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2716} |
| `desktopOtherPssKb` | {'int': 2716} |
| `egressTunnelPssKb` | {'int': 2716} |
| `execDaemonPrimaryPssKb` | {'int': 2716} |
| `execDaemonWindowProcesses` | {'int': 2716} |
| `execDaemonWindowPssKb` | {'int': 2716} |
| `exitWatchPssKb` | {'int': 2716} |
| `kind` | {'str': 2716} |
| `memoryTuning` | {'bool': 2716} |
| `memoryWatchPssKb` | {'int': 2716} |
| `picomPssKb` | {'int': 2716} |
| `playwrightServerPssKb` | {'int': 2716} |
| `playwrightWorkerPssKb` | {'int': 2716} |
| `sandHostPssKb` | {'int': 2716} |
| `sessionSyncPssKb` | {'int': 2716} |
| `storeFusePssKb` | {'int': 2716} |
| `supervisorPssKb` | {'int': 2716} |
| `systemdJournaldPssKb` | {'int': 2716} |
| `systemdOtherPssKb` | {'int': 2716} |
| `trustAnchorsPssKb` | {'int': 2716} |
| `uaGovernorPssKb` | {'int': 2716} |
| `unrecognizedNodeProcesses` | {'int': 2716} |
| `unrecognizedNodePssKb` | {'int': 2716} |
| `unrecognizedOtherPssKb` | {'int': 2716} |
| `webBotAuthPssKb` | {'int': 2716} |
| `websockifyPssKb` | {'int': 2716} |
| `windowRouterPssKb` | {'int': 2716} |
| `x11vncPssKb` | {'int': 2716} |
| `xfcePanelPssKb` | {'int': 2716} |
| `xfwm4PssKb` | {'int': 2716} |
| `xvfbPssKb` | {'int': 2716} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 544} |
| `kind` | {'str': 544} |
| `source` | {'str': 544} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2716 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
