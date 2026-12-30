# sandbox_telemetry_parse — 2026-12-30 16:35:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3360261 lines=4772
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2169 |
| `process_role_sample` | 2169 |
| `store_fuse_start` | 426 |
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
| `chromeBrowserPssKb` | {'int': 2169} |
| `chromeGpuPssKb` | {'int': 2169} |
| `chromeOtherPssKb` | {'int': 2169} |
| `chromeProcesses` | {'int': 2169} |
| `chromeProfiles` | {'int': 2169} |
| `chromeRendererMaxPssKb` | {'int': 2169} |
| `chromeRendererPssKb` | {'int': 2169} |
| `chromeRenderers` | {'int': 2169} |
| `chromeTabs` | {'int': 2169} |
| `chromeTabsProbedProfiles` | {'int': 2169} |
| `chromeUtilityPssKb` | {'int': 2169} |
| `desktopPssKb` | {'int': 2169} |
| `hostPssKb` | {'int': 2169} |
| `initMode` | {'str': 2169} |
| `kind` | {'str': 2169} |
| `memAvailableKb` | {'int': 2169} |
| `memTotalKb` | {'int': 2169} |
| `memoryTuning` | {'bool': 2169} |
| `otherPssKb` | {'int': 2169} |
| `processes` | {'int': 2169} |
| `pssFallbackProcesses` | {'int': 2169} |
| `pssShmemKb` | {'int': 2169} |
| `shmemKb` | {'int': 2169} |
| `systemdProcesses` | {'int': 2169} |
| `systemdPssKb` | {'int': 2169} |
| `tmpfsDevShmKb` | {'int': 2169} |
| `tmpfsOtherKb` | {'int': 2169} |
| `tmpfsRunKb` | {'int': 2169} |
| `tmpfsRunUserKb` | {'int': 2169} |
| `tmpfsTailnetKb` | {'int': 2169} |
| `tmpfsTotalUsedKb` | {'int': 2169} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2169} |
| `boundedLogPssKb` | {'int': 2169} |
| `boxNodeOtherPssKb` | {'int': 2169} |
| `boxSystemPssKb` | {'int': 2169} |
| `cookiePersistPssKb` | {'int': 2169} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2169} |
| `desktopOtherPssKb` | {'int': 2169} |
| `egressTunnelPssKb` | {'int': 2169} |
| `execDaemonPrimaryPssKb` | {'int': 2169} |
| `execDaemonWindowProcesses` | {'int': 2169} |
| `execDaemonWindowPssKb` | {'int': 2169} |
| `exitWatchPssKb` | {'int': 2169} |
| `kind` | {'str': 2169} |
| `memoryTuning` | {'bool': 2169} |
| `memoryWatchPssKb` | {'int': 2169} |
| `picomPssKb` | {'int': 2169} |
| `playwrightServerPssKb` | {'int': 2169} |
| `playwrightWorkerPssKb` | {'int': 2169} |
| `sandHostPssKb` | {'int': 2169} |
| `sessionSyncPssKb` | {'int': 2169} |
| `storeFusePssKb` | {'int': 2169} |
| `supervisorPssKb` | {'int': 2169} |
| `systemdJournaldPssKb` | {'int': 2169} |
| `systemdOtherPssKb` | {'int': 2169} |
| `trustAnchorsPssKb` | {'int': 2169} |
| `uaGovernorPssKb` | {'int': 2169} |
| `unrecognizedNodeProcesses` | {'int': 2169} |
| `unrecognizedNodePssKb` | {'int': 2169} |
| `unrecognizedOtherPssKb` | {'int': 2169} |
| `webBotAuthPssKb` | {'int': 2169} |
| `websockifyPssKb` | {'int': 2169} |
| `windowRouterPssKb` | {'int': 2169} |
| `x11vncPssKb` | {'int': 2169} |
| `xfcePanelPssKb` | {'int': 2169} |
| `xfwm4PssKb` | {'int': 2169} |
| `xvfbPssKb` | {'int': 2169} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 426} |
| `kind` | {'str': 426} |
| `source` | {'str': 426} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2169 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
