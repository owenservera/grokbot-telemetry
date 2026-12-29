# sandbox_telemetry_parse — 2026-12-29 02:24:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=825058 lines=1179
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 532 |
| `process_role_sample` | 532 |
| `store_fuse_start` | 107 |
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
| `chromeBrowserPssKb` | {'int': 532} |
| `chromeGpuPssKb` | {'int': 532} |
| `chromeOtherPssKb` | {'int': 532} |
| `chromeProcesses` | {'int': 532} |
| `chromeProfiles` | {'int': 532} |
| `chromeRendererMaxPssKb` | {'int': 532} |
| `chromeRendererPssKb` | {'int': 532} |
| `chromeRenderers` | {'int': 532} |
| `chromeTabs` | {'int': 532} |
| `chromeTabsProbedProfiles` | {'int': 532} |
| `chromeUtilityPssKb` | {'int': 532} |
| `desktopPssKb` | {'int': 532} |
| `hostPssKb` | {'int': 532} |
| `initMode` | {'str': 532} |
| `kind` | {'str': 532} |
| `memAvailableKb` | {'int': 532} |
| `memTotalKb` | {'int': 532} |
| `memoryTuning` | {'bool': 532} |
| `otherPssKb` | {'int': 532} |
| `processes` | {'int': 532} |
| `pssFallbackProcesses` | {'int': 532} |
| `pssShmemKb` | {'int': 532} |
| `shmemKb` | {'int': 532} |
| `systemdProcesses` | {'int': 532} |
| `systemdPssKb` | {'int': 532} |
| `tmpfsDevShmKb` | {'int': 532} |
| `tmpfsOtherKb` | {'int': 532} |
| `tmpfsRunKb` | {'int': 532} |
| `tmpfsRunUserKb` | {'int': 532} |
| `tmpfsTailnetKb` | {'int': 532} |
| `tmpfsTotalUsedKb` | {'int': 532} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 532} |
| `boundedLogPssKb` | {'int': 532} |
| `boxNodeOtherPssKb` | {'int': 532} |
| `boxSystemPssKb` | {'int': 532} |
| `cookiePersistPssKb` | {'int': 532} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 532} |
| `desktopOtherPssKb` | {'int': 532} |
| `egressTunnelPssKb` | {'int': 532} |
| `execDaemonPrimaryPssKb` | {'int': 532} |
| `execDaemonWindowProcesses` | {'int': 532} |
| `execDaemonWindowPssKb` | {'int': 532} |
| `exitWatchPssKb` | {'int': 532} |
| `kind` | {'str': 532} |
| `memoryTuning` | {'bool': 532} |
| `memoryWatchPssKb` | {'int': 532} |
| `picomPssKb` | {'int': 532} |
| `playwrightServerPssKb` | {'int': 532} |
| `playwrightWorkerPssKb` | {'int': 532} |
| `sandHostPssKb` | {'int': 532} |
| `sessionSyncPssKb` | {'int': 532} |
| `storeFusePssKb` | {'int': 532} |
| `supervisorPssKb` | {'int': 532} |
| `systemdJournaldPssKb` | {'int': 532} |
| `systemdOtherPssKb` | {'int': 532} |
| `trustAnchorsPssKb` | {'int': 532} |
| `uaGovernorPssKb` | {'int': 532} |
| `unrecognizedNodeProcesses` | {'int': 532} |
| `unrecognizedNodePssKb` | {'int': 532} |
| `unrecognizedOtherPssKb` | {'int': 532} |
| `webBotAuthPssKb` | {'int': 532} |
| `websockifyPssKb` | {'int': 532} |
| `windowRouterPssKb` | {'int': 532} |
| `x11vncPssKb` | {'int': 532} |
| `xfcePanelPssKb` | {'int': 532} |
| `xfwm4PssKb` | {'int': 532} |
| `xvfbPssKb` | {'int': 532} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 107} |
| `kind` | {'str': 107} |
| `source` | {'str': 107} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=532 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
