# sandbox_telemetry_parse — 2026-12-29 16:08:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1717481 lines=2452
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1108 |
| `process_role_sample` | 1108 |
| `store_fuse_start` | 228 |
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
| `chromeBrowserPssKb` | {'int': 1108} |
| `chromeGpuPssKb` | {'int': 1108} |
| `chromeOtherPssKb` | {'int': 1108} |
| `chromeProcesses` | {'int': 1108} |
| `chromeProfiles` | {'int': 1108} |
| `chromeRendererMaxPssKb` | {'int': 1108} |
| `chromeRendererPssKb` | {'int': 1108} |
| `chromeRenderers` | {'int': 1108} |
| `chromeTabs` | {'int': 1108} |
| `chromeTabsProbedProfiles` | {'int': 1108} |
| `chromeUtilityPssKb` | {'int': 1108} |
| `desktopPssKb` | {'int': 1108} |
| `hostPssKb` | {'int': 1108} |
| `initMode` | {'str': 1108} |
| `kind` | {'str': 1108} |
| `memAvailableKb` | {'int': 1108} |
| `memTotalKb` | {'int': 1108} |
| `memoryTuning` | {'bool': 1108} |
| `otherPssKb` | {'int': 1108} |
| `processes` | {'int': 1108} |
| `pssFallbackProcesses` | {'int': 1108} |
| `pssShmemKb` | {'int': 1108} |
| `shmemKb` | {'int': 1108} |
| `systemdProcesses` | {'int': 1108} |
| `systemdPssKb` | {'int': 1108} |
| `tmpfsDevShmKb` | {'int': 1108} |
| `tmpfsOtherKb` | {'int': 1108} |
| `tmpfsRunKb` | {'int': 1108} |
| `tmpfsRunUserKb` | {'int': 1108} |
| `tmpfsTailnetKb` | {'int': 1108} |
| `tmpfsTotalUsedKb` | {'int': 1108} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1108} |
| `boundedLogPssKb` | {'int': 1108} |
| `boxNodeOtherPssKb` | {'int': 1108} |
| `boxSystemPssKb` | {'int': 1108} |
| `cookiePersistPssKb` | {'int': 1108} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1108} |
| `desktopOtherPssKb` | {'int': 1108} |
| `egressTunnelPssKb` | {'int': 1108} |
| `execDaemonPrimaryPssKb` | {'int': 1108} |
| `execDaemonWindowProcesses` | {'int': 1108} |
| `execDaemonWindowPssKb` | {'int': 1108} |
| `exitWatchPssKb` | {'int': 1108} |
| `kind` | {'str': 1108} |
| `memoryTuning` | {'bool': 1108} |
| `memoryWatchPssKb` | {'int': 1108} |
| `picomPssKb` | {'int': 1108} |
| `playwrightServerPssKb` | {'int': 1108} |
| `playwrightWorkerPssKb` | {'int': 1108} |
| `sandHostPssKb` | {'int': 1108} |
| `sessionSyncPssKb` | {'int': 1108} |
| `storeFusePssKb` | {'int': 1108} |
| `supervisorPssKb` | {'int': 1108} |
| `systemdJournaldPssKb` | {'int': 1108} |
| `systemdOtherPssKb` | {'int': 1108} |
| `trustAnchorsPssKb` | {'int': 1108} |
| `uaGovernorPssKb` | {'int': 1108} |
| `unrecognizedNodeProcesses` | {'int': 1108} |
| `unrecognizedNodePssKb` | {'int': 1108} |
| `unrecognizedOtherPssKb` | {'int': 1108} |
| `webBotAuthPssKb` | {'int': 1108} |
| `websockifyPssKb` | {'int': 1108} |
| `windowRouterPssKb` | {'int': 1108} |
| `x11vncPssKb` | {'int': 1108} |
| `xfcePanelPssKb` | {'int': 1108} |
| `xfwm4PssKb` | {'int': 1108} |
| `xvfbPssKb` | {'int': 1108} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 228} |
| `kind` | {'str': 228} |
| `source` | {'str': 228} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1108 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
