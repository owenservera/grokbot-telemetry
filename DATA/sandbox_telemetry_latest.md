# sandbox_telemetry_parse — 2026-12-29 10:00:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1325193 lines=1887
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 855 |
| `process_role_sample` | 855 |
| `store_fuse_start` | 169 |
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
| `chromeBrowserPssKb` | {'int': 855} |
| `chromeGpuPssKb` | {'int': 855} |
| `chromeOtherPssKb` | {'int': 855} |
| `chromeProcesses` | {'int': 855} |
| `chromeProfiles` | {'int': 855} |
| `chromeRendererMaxPssKb` | {'int': 855} |
| `chromeRendererPssKb` | {'int': 855} |
| `chromeRenderers` | {'int': 855} |
| `chromeTabs` | {'int': 855} |
| `chromeTabsProbedProfiles` | {'int': 855} |
| `chromeUtilityPssKb` | {'int': 855} |
| `desktopPssKb` | {'int': 855} |
| `hostPssKb` | {'int': 855} |
| `initMode` | {'str': 855} |
| `kind` | {'str': 855} |
| `memAvailableKb` | {'int': 855} |
| `memTotalKb` | {'int': 855} |
| `memoryTuning` | {'bool': 855} |
| `otherPssKb` | {'int': 855} |
| `processes` | {'int': 855} |
| `pssFallbackProcesses` | {'int': 855} |
| `pssShmemKb` | {'int': 855} |
| `shmemKb` | {'int': 855} |
| `systemdProcesses` | {'int': 855} |
| `systemdPssKb` | {'int': 855} |
| `tmpfsDevShmKb` | {'int': 855} |
| `tmpfsOtherKb` | {'int': 855} |
| `tmpfsRunKb` | {'int': 855} |
| `tmpfsRunUserKb` | {'int': 855} |
| `tmpfsTailnetKb` | {'int': 855} |
| `tmpfsTotalUsedKb` | {'int': 855} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 855} |
| `boundedLogPssKb` | {'int': 855} |
| `boxNodeOtherPssKb` | {'int': 855} |
| `boxSystemPssKb` | {'int': 855} |
| `cookiePersistPssKb` | {'int': 855} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 855} |
| `desktopOtherPssKb` | {'int': 855} |
| `egressTunnelPssKb` | {'int': 855} |
| `execDaemonPrimaryPssKb` | {'int': 855} |
| `execDaemonWindowProcesses` | {'int': 855} |
| `execDaemonWindowPssKb` | {'int': 855} |
| `exitWatchPssKb` | {'int': 855} |
| `kind` | {'str': 855} |
| `memoryTuning` | {'bool': 855} |
| `memoryWatchPssKb` | {'int': 855} |
| `picomPssKb` | {'int': 855} |
| `playwrightServerPssKb` | {'int': 855} |
| `playwrightWorkerPssKb` | {'int': 855} |
| `sandHostPssKb` | {'int': 855} |
| `sessionSyncPssKb` | {'int': 855} |
| `storeFusePssKb` | {'int': 855} |
| `supervisorPssKb` | {'int': 855} |
| `systemdJournaldPssKb` | {'int': 855} |
| `systemdOtherPssKb` | {'int': 855} |
| `trustAnchorsPssKb` | {'int': 855} |
| `uaGovernorPssKb` | {'int': 855} |
| `unrecognizedNodeProcesses` | {'int': 855} |
| `unrecognizedNodePssKb` | {'int': 855} |
| `unrecognizedOtherPssKb` | {'int': 855} |
| `webBotAuthPssKb` | {'int': 855} |
| `websockifyPssKb` | {'int': 855} |
| `windowRouterPssKb` | {'int': 855} |
| `x11vncPssKb` | {'int': 855} |
| `xfcePanelPssKb` | {'int': 855} |
| `xfwm4PssKb` | {'int': 855} |
| `xvfbPssKb` | {'int': 855} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 169} |
| `kind` | {'str': 169} |
| `source` | {'str': 169} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=855 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
