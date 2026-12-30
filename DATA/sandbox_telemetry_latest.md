# sandbox_telemetry_parse — 2026-12-30 09:38:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2906012 lines=4124
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1876 |
| `process_role_sample` | 1876 |
| `store_fuse_start` | 364 |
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
| `chromeBrowserPssKb` | {'int': 1876} |
| `chromeGpuPssKb` | {'int': 1876} |
| `chromeOtherPssKb` | {'int': 1876} |
| `chromeProcesses` | {'int': 1876} |
| `chromeProfiles` | {'int': 1876} |
| `chromeRendererMaxPssKb` | {'int': 1876} |
| `chromeRendererPssKb` | {'int': 1876} |
| `chromeRenderers` | {'int': 1876} |
| `chromeTabs` | {'int': 1876} |
| `chromeTabsProbedProfiles` | {'int': 1876} |
| `chromeUtilityPssKb` | {'int': 1876} |
| `desktopPssKb` | {'int': 1876} |
| `hostPssKb` | {'int': 1876} |
| `initMode` | {'str': 1876} |
| `kind` | {'str': 1876} |
| `memAvailableKb` | {'int': 1876} |
| `memTotalKb` | {'int': 1876} |
| `memoryTuning` | {'bool': 1876} |
| `otherPssKb` | {'int': 1876} |
| `processes` | {'int': 1876} |
| `pssFallbackProcesses` | {'int': 1876} |
| `pssShmemKb` | {'int': 1876} |
| `shmemKb` | {'int': 1876} |
| `systemdProcesses` | {'int': 1876} |
| `systemdPssKb` | {'int': 1876} |
| `tmpfsDevShmKb` | {'int': 1876} |
| `tmpfsOtherKb` | {'int': 1876} |
| `tmpfsRunKb` | {'int': 1876} |
| `tmpfsRunUserKb` | {'int': 1876} |
| `tmpfsTailnetKb` | {'int': 1876} |
| `tmpfsTotalUsedKb` | {'int': 1876} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1876} |
| `boundedLogPssKb` | {'int': 1876} |
| `boxNodeOtherPssKb` | {'int': 1876} |
| `boxSystemPssKb` | {'int': 1876} |
| `cookiePersistPssKb` | {'int': 1876} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1876} |
| `desktopOtherPssKb` | {'int': 1876} |
| `egressTunnelPssKb` | {'int': 1876} |
| `execDaemonPrimaryPssKb` | {'int': 1876} |
| `execDaemonWindowProcesses` | {'int': 1876} |
| `execDaemonWindowPssKb` | {'int': 1876} |
| `exitWatchPssKb` | {'int': 1876} |
| `kind` | {'str': 1876} |
| `memoryTuning` | {'bool': 1876} |
| `memoryWatchPssKb` | {'int': 1876} |
| `picomPssKb` | {'int': 1876} |
| `playwrightServerPssKb` | {'int': 1876} |
| `playwrightWorkerPssKb` | {'int': 1876} |
| `sandHostPssKb` | {'int': 1876} |
| `sessionSyncPssKb` | {'int': 1876} |
| `storeFusePssKb` | {'int': 1876} |
| `supervisorPssKb` | {'int': 1876} |
| `systemdJournaldPssKb` | {'int': 1876} |
| `systemdOtherPssKb` | {'int': 1876} |
| `trustAnchorsPssKb` | {'int': 1876} |
| `uaGovernorPssKb` | {'int': 1876} |
| `unrecognizedNodeProcesses` | {'int': 1876} |
| `unrecognizedNodePssKb` | {'int': 1876} |
| `unrecognizedOtherPssKb` | {'int': 1876} |
| `webBotAuthPssKb` | {'int': 1876} |
| `websockifyPssKb` | {'int': 1876} |
| `windowRouterPssKb` | {'int': 1876} |
| `x11vncPssKb` | {'int': 1876} |
| `xfcePanelPssKb` | {'int': 1876} |
| `xfwm4PssKb` | {'int': 1876} |
| `xvfbPssKb` | {'int': 1876} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 364} |
| `kind` | {'str': 364} |
| `source` | {'str': 364} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1876 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
