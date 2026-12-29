# sandbox_telemetry_parse — 2026-12-29 04:25:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=956936 lines=1369
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 617 |
| `process_role_sample` | 617 |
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
| `chromeBrowserPssKb` | {'int': 617} |
| `chromeGpuPssKb` | {'int': 617} |
| `chromeOtherPssKb` | {'int': 617} |
| `chromeProcesses` | {'int': 617} |
| `chromeProfiles` | {'int': 617} |
| `chromeRendererMaxPssKb` | {'int': 617} |
| `chromeRendererPssKb` | {'int': 617} |
| `chromeRenderers` | {'int': 617} |
| `chromeTabs` | {'int': 617} |
| `chromeTabsProbedProfiles` | {'int': 617} |
| `chromeUtilityPssKb` | {'int': 617} |
| `desktopPssKb` | {'int': 617} |
| `hostPssKb` | {'int': 617} |
| `initMode` | {'str': 617} |
| `kind` | {'str': 617} |
| `memAvailableKb` | {'int': 617} |
| `memTotalKb` | {'int': 617} |
| `memoryTuning` | {'bool': 617} |
| `otherPssKb` | {'int': 617} |
| `processes` | {'int': 617} |
| `pssFallbackProcesses` | {'int': 617} |
| `pssShmemKb` | {'int': 617} |
| `shmemKb` | {'int': 617} |
| `systemdProcesses` | {'int': 617} |
| `systemdPssKb` | {'int': 617} |
| `tmpfsDevShmKb` | {'int': 617} |
| `tmpfsOtherKb` | {'int': 617} |
| `tmpfsRunKb` | {'int': 617} |
| `tmpfsRunUserKb` | {'int': 617} |
| `tmpfsTailnetKb` | {'int': 617} |
| `tmpfsTotalUsedKb` | {'int': 617} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 617} |
| `boundedLogPssKb` | {'int': 617} |
| `boxNodeOtherPssKb` | {'int': 617} |
| `boxSystemPssKb` | {'int': 617} |
| `cookiePersistPssKb` | {'int': 617} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 617} |
| `desktopOtherPssKb` | {'int': 617} |
| `egressTunnelPssKb` | {'int': 617} |
| `execDaemonPrimaryPssKb` | {'int': 617} |
| `execDaemonWindowProcesses` | {'int': 617} |
| `execDaemonWindowPssKb` | {'int': 617} |
| `exitWatchPssKb` | {'int': 617} |
| `kind` | {'str': 617} |
| `memoryTuning` | {'bool': 617} |
| `memoryWatchPssKb` | {'int': 617} |
| `picomPssKb` | {'int': 617} |
| `playwrightServerPssKb` | {'int': 617} |
| `playwrightWorkerPssKb` | {'int': 617} |
| `sandHostPssKb` | {'int': 617} |
| `sessionSyncPssKb` | {'int': 617} |
| `storeFusePssKb` | {'int': 617} |
| `supervisorPssKb` | {'int': 617} |
| `systemdJournaldPssKb` | {'int': 617} |
| `systemdOtherPssKb` | {'int': 617} |
| `trustAnchorsPssKb` | {'int': 617} |
| `uaGovernorPssKb` | {'int': 617} |
| `unrecognizedNodeProcesses` | {'int': 617} |
| `unrecognizedNodePssKb` | {'int': 617} |
| `unrecognizedOtherPssKb` | {'int': 617} |
| `webBotAuthPssKb` | {'int': 617} |
| `websockifyPssKb` | {'int': 617} |
| `windowRouterPssKb` | {'int': 617} |
| `x11vncPssKb` | {'int': 617} |
| `xfcePanelPssKb` | {'int': 617} |
| `xfwm4PssKb` | {'int': 617} |
| `xvfbPssKb` | {'int': 617} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=617 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
