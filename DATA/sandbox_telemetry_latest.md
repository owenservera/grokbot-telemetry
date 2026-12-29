# sandbox_telemetry_parse — 2026-12-29 04:22:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=952331 lines=1363
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 614 |
| `process_role_sample` | 614 |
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
| `chromeBrowserPssKb` | {'int': 614} |
| `chromeGpuPssKb` | {'int': 614} |
| `chromeOtherPssKb` | {'int': 614} |
| `chromeProcesses` | {'int': 614} |
| `chromeProfiles` | {'int': 614} |
| `chromeRendererMaxPssKb` | {'int': 614} |
| `chromeRendererPssKb` | {'int': 614} |
| `chromeRenderers` | {'int': 614} |
| `chromeTabs` | {'int': 614} |
| `chromeTabsProbedProfiles` | {'int': 614} |
| `chromeUtilityPssKb` | {'int': 614} |
| `desktopPssKb` | {'int': 614} |
| `hostPssKb` | {'int': 614} |
| `initMode` | {'str': 614} |
| `kind` | {'str': 614} |
| `memAvailableKb` | {'int': 614} |
| `memTotalKb` | {'int': 614} |
| `memoryTuning` | {'bool': 614} |
| `otherPssKb` | {'int': 614} |
| `processes` | {'int': 614} |
| `pssFallbackProcesses` | {'int': 614} |
| `pssShmemKb` | {'int': 614} |
| `shmemKb` | {'int': 614} |
| `systemdProcesses` | {'int': 614} |
| `systemdPssKb` | {'int': 614} |
| `tmpfsDevShmKb` | {'int': 614} |
| `tmpfsOtherKb` | {'int': 614} |
| `tmpfsRunKb` | {'int': 614} |
| `tmpfsRunUserKb` | {'int': 614} |
| `tmpfsTailnetKb` | {'int': 614} |
| `tmpfsTotalUsedKb` | {'int': 614} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 614} |
| `boundedLogPssKb` | {'int': 614} |
| `boxNodeOtherPssKb` | {'int': 614} |
| `boxSystemPssKb` | {'int': 614} |
| `cookiePersistPssKb` | {'int': 614} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 614} |
| `desktopOtherPssKb` | {'int': 614} |
| `egressTunnelPssKb` | {'int': 614} |
| `execDaemonPrimaryPssKb` | {'int': 614} |
| `execDaemonWindowProcesses` | {'int': 614} |
| `execDaemonWindowPssKb` | {'int': 614} |
| `exitWatchPssKb` | {'int': 614} |
| `kind` | {'str': 614} |
| `memoryTuning` | {'bool': 614} |
| `memoryWatchPssKb` | {'int': 614} |
| `picomPssKb` | {'int': 614} |
| `playwrightServerPssKb` | {'int': 614} |
| `playwrightWorkerPssKb` | {'int': 614} |
| `sandHostPssKb` | {'int': 614} |
| `sessionSyncPssKb` | {'int': 614} |
| `storeFusePssKb` | {'int': 614} |
| `supervisorPssKb` | {'int': 614} |
| `systemdJournaldPssKb` | {'int': 614} |
| `systemdOtherPssKb` | {'int': 614} |
| `trustAnchorsPssKb` | {'int': 614} |
| `uaGovernorPssKb` | {'int': 614} |
| `unrecognizedNodeProcesses` | {'int': 614} |
| `unrecognizedNodePssKb` | {'int': 614} |
| `unrecognizedOtherPssKb` | {'int': 614} |
| `webBotAuthPssKb` | {'int': 614} |
| `websockifyPssKb` | {'int': 614} |
| `windowRouterPssKb` | {'int': 614} |
| `x11vncPssKb` | {'int': 614} |
| `xfcePanelPssKb` | {'int': 614} |
| `xfwm4PssKb` | {'int': 614} |
| `xvfbPssKb` | {'int': 614} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=614 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
