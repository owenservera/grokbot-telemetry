# sandbox_telemetry_parse — 2026-12-30 23:08:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3786906 lines=5385
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2444 |
| `process_role_sample` | 2444 |
| `store_fuse_start` | 485 |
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
| `chromeBrowserPssKb` | {'int': 2444} |
| `chromeGpuPssKb` | {'int': 2444} |
| `chromeOtherPssKb` | {'int': 2444} |
| `chromeProcesses` | {'int': 2444} |
| `chromeProfiles` | {'int': 2444} |
| `chromeRendererMaxPssKb` | {'int': 2444} |
| `chromeRendererPssKb` | {'int': 2444} |
| `chromeRenderers` | {'int': 2444} |
| `chromeTabs` | {'int': 2444} |
| `chromeTabsProbedProfiles` | {'int': 2444} |
| `chromeUtilityPssKb` | {'int': 2444} |
| `desktopPssKb` | {'int': 2444} |
| `hostPssKb` | {'int': 2444} |
| `initMode` | {'str': 2444} |
| `kind` | {'str': 2444} |
| `memAvailableKb` | {'int': 2444} |
| `memTotalKb` | {'int': 2444} |
| `memoryTuning` | {'bool': 2444} |
| `otherPssKb` | {'int': 2444} |
| `processes` | {'int': 2444} |
| `pssFallbackProcesses` | {'int': 2444} |
| `pssShmemKb` | {'int': 2444} |
| `shmemKb` | {'int': 2444} |
| `systemdProcesses` | {'int': 2444} |
| `systemdPssKb` | {'int': 2444} |
| `tmpfsDevShmKb` | {'int': 2444} |
| `tmpfsOtherKb` | {'int': 2444} |
| `tmpfsRunKb` | {'int': 2444} |
| `tmpfsRunUserKb` | {'int': 2444} |
| `tmpfsTailnetKb` | {'int': 2444} |
| `tmpfsTotalUsedKb` | {'int': 2444} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2444} |
| `boundedLogPssKb` | {'int': 2444} |
| `boxNodeOtherPssKb` | {'int': 2444} |
| `boxSystemPssKb` | {'int': 2444} |
| `cookiePersistPssKb` | {'int': 2444} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2444} |
| `desktopOtherPssKb` | {'int': 2444} |
| `egressTunnelPssKb` | {'int': 2444} |
| `execDaemonPrimaryPssKb` | {'int': 2444} |
| `execDaemonWindowProcesses` | {'int': 2444} |
| `execDaemonWindowPssKb` | {'int': 2444} |
| `exitWatchPssKb` | {'int': 2444} |
| `kind` | {'str': 2444} |
| `memoryTuning` | {'bool': 2444} |
| `memoryWatchPssKb` | {'int': 2444} |
| `picomPssKb` | {'int': 2444} |
| `playwrightServerPssKb` | {'int': 2444} |
| `playwrightWorkerPssKb` | {'int': 2444} |
| `sandHostPssKb` | {'int': 2444} |
| `sessionSyncPssKb` | {'int': 2444} |
| `storeFusePssKb` | {'int': 2444} |
| `supervisorPssKb` | {'int': 2444} |
| `systemdJournaldPssKb` | {'int': 2444} |
| `systemdOtherPssKb` | {'int': 2444} |
| `trustAnchorsPssKb` | {'int': 2444} |
| `uaGovernorPssKb` | {'int': 2444} |
| `unrecognizedNodeProcesses` | {'int': 2444} |
| `unrecognizedNodePssKb` | {'int': 2444} |
| `unrecognizedOtherPssKb` | {'int': 2444} |
| `webBotAuthPssKb` | {'int': 2444} |
| `websockifyPssKb` | {'int': 2444} |
| `windowRouterPssKb` | {'int': 2444} |
| `x11vncPssKb` | {'int': 2444} |
| `xfcePanelPssKb` | {'int': 2444} |
| `xfwm4PssKb` | {'int': 2444} |
| `xvfbPssKb` | {'int': 2444} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 485} |
| `kind` | {'str': 485} |
| `source` | {'str': 485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2444 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
