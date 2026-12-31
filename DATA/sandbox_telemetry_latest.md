# sandbox_telemetry_parse — 2026-12-31 05:35:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4204004 lines=5982
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2713 |
| `process_role_sample` | 2713 |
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
| `chromeBrowserPssKb` | {'int': 2713} |
| `chromeGpuPssKb` | {'int': 2713} |
| `chromeOtherPssKb` | {'int': 2713} |
| `chromeProcesses` | {'int': 2713} |
| `chromeProfiles` | {'int': 2713} |
| `chromeRendererMaxPssKb` | {'int': 2713} |
| `chromeRendererPssKb` | {'int': 2713} |
| `chromeRenderers` | {'int': 2713} |
| `chromeTabs` | {'int': 2713} |
| `chromeTabsProbedProfiles` | {'int': 2713} |
| `chromeUtilityPssKb` | {'int': 2713} |
| `desktopPssKb` | {'int': 2713} |
| `hostPssKb` | {'int': 2713} |
| `initMode` | {'str': 2713} |
| `kind` | {'str': 2713} |
| `memAvailableKb` | {'int': 2713} |
| `memTotalKb` | {'int': 2713} |
| `memoryTuning` | {'bool': 2713} |
| `otherPssKb` | {'int': 2713} |
| `processes` | {'int': 2713} |
| `pssFallbackProcesses` | {'int': 2713} |
| `pssShmemKb` | {'int': 2713} |
| `shmemKb` | {'int': 2713} |
| `systemdProcesses` | {'int': 2713} |
| `systemdPssKb` | {'int': 2713} |
| `tmpfsDevShmKb` | {'int': 2713} |
| `tmpfsOtherKb` | {'int': 2713} |
| `tmpfsRunKb` | {'int': 2713} |
| `tmpfsRunUserKb` | {'int': 2713} |
| `tmpfsTailnetKb` | {'int': 2713} |
| `tmpfsTotalUsedKb` | {'int': 2713} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2713} |
| `boundedLogPssKb` | {'int': 2713} |
| `boxNodeOtherPssKb` | {'int': 2713} |
| `boxSystemPssKb` | {'int': 2713} |
| `cookiePersistPssKb` | {'int': 2713} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2713} |
| `desktopOtherPssKb` | {'int': 2713} |
| `egressTunnelPssKb` | {'int': 2713} |
| `execDaemonPrimaryPssKb` | {'int': 2713} |
| `execDaemonWindowProcesses` | {'int': 2713} |
| `execDaemonWindowPssKb` | {'int': 2713} |
| `exitWatchPssKb` | {'int': 2713} |
| `kind` | {'str': 2713} |
| `memoryTuning` | {'bool': 2713} |
| `memoryWatchPssKb` | {'int': 2713} |
| `picomPssKb` | {'int': 2713} |
| `playwrightServerPssKb` | {'int': 2713} |
| `playwrightWorkerPssKb` | {'int': 2713} |
| `sandHostPssKb` | {'int': 2713} |
| `sessionSyncPssKb` | {'int': 2713} |
| `storeFusePssKb` | {'int': 2713} |
| `supervisorPssKb` | {'int': 2713} |
| `systemdJournaldPssKb` | {'int': 2713} |
| `systemdOtherPssKb` | {'int': 2713} |
| `trustAnchorsPssKb` | {'int': 2713} |
| `uaGovernorPssKb` | {'int': 2713} |
| `unrecognizedNodeProcesses` | {'int': 2713} |
| `unrecognizedNodePssKb` | {'int': 2713} |
| `unrecognizedOtherPssKb` | {'int': 2713} |
| `webBotAuthPssKb` | {'int': 2713} |
| `websockifyPssKb` | {'int': 2713} |
| `windowRouterPssKb` | {'int': 2713} |
| `x11vncPssKb` | {'int': 2713} |
| `xfcePanelPssKb` | {'int': 2713} |
| `xfwm4PssKb` | {'int': 2713} |
| `xvfbPssKb` | {'int': 2713} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 544} |
| `kind` | {'str': 544} |
| `source` | {'str': 544} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2713 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
