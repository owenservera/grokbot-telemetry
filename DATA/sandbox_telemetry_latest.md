# sandbox_telemetry_parse — 2026-12-31 04:48:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4151295 lines=5907
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2679 |
| `process_role_sample` | 2679 |
| `store_fuse_start` | 537 |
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
| `chromeBrowserPssKb` | {'int': 2679} |
| `chromeGpuPssKb` | {'int': 2679} |
| `chromeOtherPssKb` | {'int': 2679} |
| `chromeProcesses` | {'int': 2679} |
| `chromeProfiles` | {'int': 2679} |
| `chromeRendererMaxPssKb` | {'int': 2679} |
| `chromeRendererPssKb` | {'int': 2679} |
| `chromeRenderers` | {'int': 2679} |
| `chromeTabs` | {'int': 2679} |
| `chromeTabsProbedProfiles` | {'int': 2679} |
| `chromeUtilityPssKb` | {'int': 2679} |
| `desktopPssKb` | {'int': 2679} |
| `hostPssKb` | {'int': 2679} |
| `initMode` | {'str': 2679} |
| `kind` | {'str': 2679} |
| `memAvailableKb` | {'int': 2679} |
| `memTotalKb` | {'int': 2679} |
| `memoryTuning` | {'bool': 2679} |
| `otherPssKb` | {'int': 2679} |
| `processes` | {'int': 2679} |
| `pssFallbackProcesses` | {'int': 2679} |
| `pssShmemKb` | {'int': 2679} |
| `shmemKb` | {'int': 2679} |
| `systemdProcesses` | {'int': 2679} |
| `systemdPssKb` | {'int': 2679} |
| `tmpfsDevShmKb` | {'int': 2679} |
| `tmpfsOtherKb` | {'int': 2679} |
| `tmpfsRunKb` | {'int': 2679} |
| `tmpfsRunUserKb` | {'int': 2679} |
| `tmpfsTailnetKb` | {'int': 2679} |
| `tmpfsTotalUsedKb` | {'int': 2679} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2679} |
| `boundedLogPssKb` | {'int': 2679} |
| `boxNodeOtherPssKb` | {'int': 2679} |
| `boxSystemPssKb` | {'int': 2679} |
| `cookiePersistPssKb` | {'int': 2679} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2679} |
| `desktopOtherPssKb` | {'int': 2679} |
| `egressTunnelPssKb` | {'int': 2679} |
| `execDaemonPrimaryPssKb` | {'int': 2679} |
| `execDaemonWindowProcesses` | {'int': 2679} |
| `execDaemonWindowPssKb` | {'int': 2679} |
| `exitWatchPssKb` | {'int': 2679} |
| `kind` | {'str': 2679} |
| `memoryTuning` | {'bool': 2679} |
| `memoryWatchPssKb` | {'int': 2679} |
| `picomPssKb` | {'int': 2679} |
| `playwrightServerPssKb` | {'int': 2679} |
| `playwrightWorkerPssKb` | {'int': 2679} |
| `sandHostPssKb` | {'int': 2679} |
| `sessionSyncPssKb` | {'int': 2679} |
| `storeFusePssKb` | {'int': 2679} |
| `supervisorPssKb` | {'int': 2679} |
| `systemdJournaldPssKb` | {'int': 2679} |
| `systemdOtherPssKb` | {'int': 2679} |
| `trustAnchorsPssKb` | {'int': 2679} |
| `uaGovernorPssKb` | {'int': 2679} |
| `unrecognizedNodeProcesses` | {'int': 2679} |
| `unrecognizedNodePssKb` | {'int': 2679} |
| `unrecognizedOtherPssKb` | {'int': 2679} |
| `webBotAuthPssKb` | {'int': 2679} |
| `websockifyPssKb` | {'int': 2679} |
| `windowRouterPssKb` | {'int': 2679} |
| `x11vncPssKb` | {'int': 2679} |
| `xfcePanelPssKb` | {'int': 2679} |
| `xfwm4PssKb` | {'int': 2679} |
| `xvfbPssKb` | {'int': 2679} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 537} |
| `kind` | {'str': 537} |
| `source` | {'str': 537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2679 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
