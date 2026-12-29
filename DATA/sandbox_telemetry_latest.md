# sandbox_telemetry_parse — 2026-12-29 03:16:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=876420 lines=1255
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 565 |
| `process_role_sample` | 565 |
| `store_fuse_start` | 117 |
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
| `chromeBrowserPssKb` | {'int': 565} |
| `chromeGpuPssKb` | {'int': 565} |
| `chromeOtherPssKb` | {'int': 565} |
| `chromeProcesses` | {'int': 565} |
| `chromeProfiles` | {'int': 565} |
| `chromeRendererMaxPssKb` | {'int': 565} |
| `chromeRendererPssKb` | {'int': 565} |
| `chromeRenderers` | {'int': 565} |
| `chromeTabs` | {'int': 565} |
| `chromeTabsProbedProfiles` | {'int': 565} |
| `chromeUtilityPssKb` | {'int': 565} |
| `desktopPssKb` | {'int': 565} |
| `hostPssKb` | {'int': 565} |
| `initMode` | {'str': 565} |
| `kind` | {'str': 565} |
| `memAvailableKb` | {'int': 565} |
| `memTotalKb` | {'int': 565} |
| `memoryTuning` | {'bool': 565} |
| `otherPssKb` | {'int': 565} |
| `processes` | {'int': 565} |
| `pssFallbackProcesses` | {'int': 565} |
| `pssShmemKb` | {'int': 565} |
| `shmemKb` | {'int': 565} |
| `systemdProcesses` | {'int': 565} |
| `systemdPssKb` | {'int': 565} |
| `tmpfsDevShmKb` | {'int': 565} |
| `tmpfsOtherKb` | {'int': 565} |
| `tmpfsRunKb` | {'int': 565} |
| `tmpfsRunUserKb` | {'int': 565} |
| `tmpfsTailnetKb` | {'int': 565} |
| `tmpfsTotalUsedKb` | {'int': 565} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 565} |
| `boundedLogPssKb` | {'int': 565} |
| `boxNodeOtherPssKb` | {'int': 565} |
| `boxSystemPssKb` | {'int': 565} |
| `cookiePersistPssKb` | {'int': 565} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 565} |
| `desktopOtherPssKb` | {'int': 565} |
| `egressTunnelPssKb` | {'int': 565} |
| `execDaemonPrimaryPssKb` | {'int': 565} |
| `execDaemonWindowProcesses` | {'int': 565} |
| `execDaemonWindowPssKb` | {'int': 565} |
| `exitWatchPssKb` | {'int': 565} |
| `kind` | {'str': 565} |
| `memoryTuning` | {'bool': 565} |
| `memoryWatchPssKb` | {'int': 565} |
| `picomPssKb` | {'int': 565} |
| `playwrightServerPssKb` | {'int': 565} |
| `playwrightWorkerPssKb` | {'int': 565} |
| `sandHostPssKb` | {'int': 565} |
| `sessionSyncPssKb` | {'int': 565} |
| `storeFusePssKb` | {'int': 565} |
| `supervisorPssKb` | {'int': 565} |
| `systemdJournaldPssKb` | {'int': 565} |
| `systemdOtherPssKb` | {'int': 565} |
| `trustAnchorsPssKb` | {'int': 565} |
| `uaGovernorPssKb` | {'int': 565} |
| `unrecognizedNodeProcesses` | {'int': 565} |
| `unrecognizedNodePssKb` | {'int': 565} |
| `unrecognizedOtherPssKb` | {'int': 565} |
| `webBotAuthPssKb` | {'int': 565} |
| `websockifyPssKb` | {'int': 565} |
| `windowRouterPssKb` | {'int': 565} |
| `x11vncPssKb` | {'int': 565} |
| `xfcePanelPssKb` | {'int': 565} |
| `xfwm4PssKb` | {'int': 565} |
| `xvfbPssKb` | {'int': 565} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 117} |
| `kind` | {'str': 117} |
| `source` | {'str': 117} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=565 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
