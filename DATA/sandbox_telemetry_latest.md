# sandbox_telemetry_parse — 2026-12-29 04:29:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=961541 lines=1375
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 620 |
| `process_role_sample` | 620 |
| `store_fuse_start` | 127 |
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
| `chromeBrowserPssKb` | {'int': 620} |
| `chromeGpuPssKb` | {'int': 620} |
| `chromeOtherPssKb` | {'int': 620} |
| `chromeProcesses` | {'int': 620} |
| `chromeProfiles` | {'int': 620} |
| `chromeRendererMaxPssKb` | {'int': 620} |
| `chromeRendererPssKb` | {'int': 620} |
| `chromeRenderers` | {'int': 620} |
| `chromeTabs` | {'int': 620} |
| `chromeTabsProbedProfiles` | {'int': 620} |
| `chromeUtilityPssKb` | {'int': 620} |
| `desktopPssKb` | {'int': 620} |
| `hostPssKb` | {'int': 620} |
| `initMode` | {'str': 620} |
| `kind` | {'str': 620} |
| `memAvailableKb` | {'int': 620} |
| `memTotalKb` | {'int': 620} |
| `memoryTuning` | {'bool': 620} |
| `otherPssKb` | {'int': 620} |
| `processes` | {'int': 620} |
| `pssFallbackProcesses` | {'int': 620} |
| `pssShmemKb` | {'int': 620} |
| `shmemKb` | {'int': 620} |
| `systemdProcesses` | {'int': 620} |
| `systemdPssKb` | {'int': 620} |
| `tmpfsDevShmKb` | {'int': 620} |
| `tmpfsOtherKb` | {'int': 620} |
| `tmpfsRunKb` | {'int': 620} |
| `tmpfsRunUserKb` | {'int': 620} |
| `tmpfsTailnetKb` | {'int': 620} |
| `tmpfsTotalUsedKb` | {'int': 620} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 620} |
| `boundedLogPssKb` | {'int': 620} |
| `boxNodeOtherPssKb` | {'int': 620} |
| `boxSystemPssKb` | {'int': 620} |
| `cookiePersistPssKb` | {'int': 620} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 620} |
| `desktopOtherPssKb` | {'int': 620} |
| `egressTunnelPssKb` | {'int': 620} |
| `execDaemonPrimaryPssKb` | {'int': 620} |
| `execDaemonWindowProcesses` | {'int': 620} |
| `execDaemonWindowPssKb` | {'int': 620} |
| `exitWatchPssKb` | {'int': 620} |
| `kind` | {'str': 620} |
| `memoryTuning` | {'bool': 620} |
| `memoryWatchPssKb` | {'int': 620} |
| `picomPssKb` | {'int': 620} |
| `playwrightServerPssKb` | {'int': 620} |
| `playwrightWorkerPssKb` | {'int': 620} |
| `sandHostPssKb` | {'int': 620} |
| `sessionSyncPssKb` | {'int': 620} |
| `storeFusePssKb` | {'int': 620} |
| `supervisorPssKb` | {'int': 620} |
| `systemdJournaldPssKb` | {'int': 620} |
| `systemdOtherPssKb` | {'int': 620} |
| `trustAnchorsPssKb` | {'int': 620} |
| `uaGovernorPssKb` | {'int': 620} |
| `unrecognizedNodeProcesses` | {'int': 620} |
| `unrecognizedNodePssKb` | {'int': 620} |
| `unrecognizedOtherPssKb` | {'int': 620} |
| `webBotAuthPssKb` | {'int': 620} |
| `websockifyPssKb` | {'int': 620} |
| `windowRouterPssKb` | {'int': 620} |
| `x11vncPssKb` | {'int': 620} |
| `xfcePanelPssKb` | {'int': 620} |
| `xfwm4PssKb` | {'int': 620} |
| `xvfbPssKb` | {'int': 620} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=620 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
