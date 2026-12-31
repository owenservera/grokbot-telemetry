# sandbox_telemetry_parse — 2026-12-31 09:39:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4456813 lines=6344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2876 |
| `process_role_sample` | 2876 |
| `store_fuse_start` | 580 |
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
| `chromeBrowserPssKb` | {'int': 2876} |
| `chromeGpuPssKb` | {'int': 2876} |
| `chromeOtherPssKb` | {'int': 2876} |
| `chromeProcesses` | {'int': 2876} |
| `chromeProfiles` | {'int': 2876} |
| `chromeRendererMaxPssKb` | {'int': 2876} |
| `chromeRendererPssKb` | {'int': 2876} |
| `chromeRenderers` | {'int': 2876} |
| `chromeTabs` | {'int': 2876} |
| `chromeTabsProbedProfiles` | {'int': 2876} |
| `chromeUtilityPssKb` | {'int': 2876} |
| `desktopPssKb` | {'int': 2876} |
| `hostPssKb` | {'int': 2876} |
| `initMode` | {'str': 2876} |
| `kind` | {'str': 2876} |
| `memAvailableKb` | {'int': 2876} |
| `memTotalKb` | {'int': 2876} |
| `memoryTuning` | {'bool': 2876} |
| `otherPssKb` | {'int': 2876} |
| `processes` | {'int': 2876} |
| `pssFallbackProcesses` | {'int': 2876} |
| `pssShmemKb` | {'int': 2876} |
| `shmemKb` | {'int': 2876} |
| `systemdProcesses` | {'int': 2876} |
| `systemdPssKb` | {'int': 2876} |
| `tmpfsDevShmKb` | {'int': 2876} |
| `tmpfsOtherKb` | {'int': 2876} |
| `tmpfsRunKb` | {'int': 2876} |
| `tmpfsRunUserKb` | {'int': 2876} |
| `tmpfsTailnetKb` | {'int': 2876} |
| `tmpfsTotalUsedKb` | {'int': 2876} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2876} |
| `boundedLogPssKb` | {'int': 2876} |
| `boxNodeOtherPssKb` | {'int': 2876} |
| `boxSystemPssKb` | {'int': 2876} |
| `cookiePersistPssKb` | {'int': 2876} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2876} |
| `desktopOtherPssKb` | {'int': 2876} |
| `egressTunnelPssKb` | {'int': 2876} |
| `execDaemonPrimaryPssKb` | {'int': 2876} |
| `execDaemonWindowProcesses` | {'int': 2876} |
| `execDaemonWindowPssKb` | {'int': 2876} |
| `exitWatchPssKb` | {'int': 2876} |
| `kind` | {'str': 2876} |
| `memoryTuning` | {'bool': 2876} |
| `memoryWatchPssKb` | {'int': 2876} |
| `picomPssKb` | {'int': 2876} |
| `playwrightServerPssKb` | {'int': 2876} |
| `playwrightWorkerPssKb` | {'int': 2876} |
| `sandHostPssKb` | {'int': 2876} |
| `sessionSyncPssKb` | {'int': 2876} |
| `storeFusePssKb` | {'int': 2876} |
| `supervisorPssKb` | {'int': 2876} |
| `systemdJournaldPssKb` | {'int': 2876} |
| `systemdOtherPssKb` | {'int': 2876} |
| `trustAnchorsPssKb` | {'int': 2876} |
| `uaGovernorPssKb` | {'int': 2876} |
| `unrecognizedNodeProcesses` | {'int': 2876} |
| `unrecognizedNodePssKb` | {'int': 2876} |
| `unrecognizedOtherPssKb` | {'int': 2876} |
| `webBotAuthPssKb` | {'int': 2876} |
| `websockifyPssKb` | {'int': 2876} |
| `windowRouterPssKb` | {'int': 2876} |
| `x11vncPssKb` | {'int': 2876} |
| `xfcePanelPssKb` | {'int': 2876} |
| `xfwm4PssKb` | {'int': 2876} |
| `xvfbPssKb` | {'int': 2876} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 580} |
| `kind` | {'str': 580} |
| `source` | {'str': 580} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2876 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
