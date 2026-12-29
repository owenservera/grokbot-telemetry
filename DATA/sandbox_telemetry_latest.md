# sandbox_telemetry_parse — 2026-12-29 04:45:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=987636 lines=1409
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 637 |
| `process_role_sample` | 637 |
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
| `chromeBrowserPssKb` | {'int': 637} |
| `chromeGpuPssKb` | {'int': 637} |
| `chromeOtherPssKb` | {'int': 637} |
| `chromeProcesses` | {'int': 637} |
| `chromeProfiles` | {'int': 637} |
| `chromeRendererMaxPssKb` | {'int': 637} |
| `chromeRendererPssKb` | {'int': 637} |
| `chromeRenderers` | {'int': 637} |
| `chromeTabs` | {'int': 637} |
| `chromeTabsProbedProfiles` | {'int': 637} |
| `chromeUtilityPssKb` | {'int': 637} |
| `desktopPssKb` | {'int': 637} |
| `hostPssKb` | {'int': 637} |
| `initMode` | {'str': 637} |
| `kind` | {'str': 637} |
| `memAvailableKb` | {'int': 637} |
| `memTotalKb` | {'int': 637} |
| `memoryTuning` | {'bool': 637} |
| `otherPssKb` | {'int': 637} |
| `processes` | {'int': 637} |
| `pssFallbackProcesses` | {'int': 637} |
| `pssShmemKb` | {'int': 637} |
| `shmemKb` | {'int': 637} |
| `systemdProcesses` | {'int': 637} |
| `systemdPssKb` | {'int': 637} |
| `tmpfsDevShmKb` | {'int': 637} |
| `tmpfsOtherKb` | {'int': 637} |
| `tmpfsRunKb` | {'int': 637} |
| `tmpfsRunUserKb` | {'int': 637} |
| `tmpfsTailnetKb` | {'int': 637} |
| `tmpfsTotalUsedKb` | {'int': 637} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 637} |
| `boundedLogPssKb` | {'int': 637} |
| `boxNodeOtherPssKb` | {'int': 637} |
| `boxSystemPssKb` | {'int': 637} |
| `cookiePersistPssKb` | {'int': 637} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 637} |
| `desktopOtherPssKb` | {'int': 637} |
| `egressTunnelPssKb` | {'int': 637} |
| `execDaemonPrimaryPssKb` | {'int': 637} |
| `execDaemonWindowProcesses` | {'int': 637} |
| `execDaemonWindowPssKb` | {'int': 637} |
| `exitWatchPssKb` | {'int': 637} |
| `kind` | {'str': 637} |
| `memoryTuning` | {'bool': 637} |
| `memoryWatchPssKb` | {'int': 637} |
| `picomPssKb` | {'int': 637} |
| `playwrightServerPssKb` | {'int': 637} |
| `playwrightWorkerPssKb` | {'int': 637} |
| `sandHostPssKb` | {'int': 637} |
| `sessionSyncPssKb` | {'int': 637} |
| `storeFusePssKb` | {'int': 637} |
| `supervisorPssKb` | {'int': 637} |
| `systemdJournaldPssKb` | {'int': 637} |
| `systemdOtherPssKb` | {'int': 637} |
| `trustAnchorsPssKb` | {'int': 637} |
| `uaGovernorPssKb` | {'int': 637} |
| `unrecognizedNodeProcesses` | {'int': 637} |
| `unrecognizedNodePssKb` | {'int': 637} |
| `unrecognizedOtherPssKb` | {'int': 637} |
| `webBotAuthPssKb` | {'int': 637} |
| `websockifyPssKb` | {'int': 637} |
| `windowRouterPssKb` | {'int': 637} |
| `x11vncPssKb` | {'int': 637} |
| `xfcePanelPssKb` | {'int': 637} |
| `xfwm4PssKb` | {'int': 637} |
| `xvfbPssKb` | {'int': 637} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=637 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
