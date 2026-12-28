# sandbox_telemetry_parse — 2026-12-28 22:44:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=567915 lines=817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 366 |
| `process_role_sample` | 366 |
| `store_fuse_start` | 77 |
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
| `chromeBrowserPssKb` | {'int': 366} |
| `chromeGpuPssKb` | {'int': 366} |
| `chromeOtherPssKb` | {'int': 366} |
| `chromeProcesses` | {'int': 366} |
| `chromeProfiles` | {'int': 366} |
| `chromeRendererMaxPssKb` | {'int': 366} |
| `chromeRendererPssKb` | {'int': 366} |
| `chromeRenderers` | {'int': 366} |
| `chromeTabs` | {'int': 366} |
| `chromeTabsProbedProfiles` | {'int': 366} |
| `chromeUtilityPssKb` | {'int': 366} |
| `desktopPssKb` | {'int': 366} |
| `hostPssKb` | {'int': 366} |
| `initMode` | {'str': 366} |
| `kind` | {'str': 366} |
| `memAvailableKb` | {'int': 366} |
| `memTotalKb` | {'int': 366} |
| `memoryTuning` | {'bool': 366} |
| `otherPssKb` | {'int': 366} |
| `processes` | {'int': 366} |
| `pssFallbackProcesses` | {'int': 366} |
| `pssShmemKb` | {'int': 366} |
| `shmemKb` | {'int': 366} |
| `systemdProcesses` | {'int': 366} |
| `systemdPssKb` | {'int': 366} |
| `tmpfsDevShmKb` | {'int': 366} |
| `tmpfsOtherKb` | {'int': 366} |
| `tmpfsRunKb` | {'int': 366} |
| `tmpfsRunUserKb` | {'int': 366} |
| `tmpfsTailnetKb` | {'int': 366} |
| `tmpfsTotalUsedKb` | {'int': 366} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 366} |
| `boundedLogPssKb` | {'int': 366} |
| `boxNodeOtherPssKb` | {'int': 366} |
| `boxSystemPssKb` | {'int': 366} |
| `cookiePersistPssKb` | {'int': 366} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 366} |
| `desktopOtherPssKb` | {'int': 366} |
| `egressTunnelPssKb` | {'int': 366} |
| `execDaemonPrimaryPssKb` | {'int': 366} |
| `execDaemonWindowProcesses` | {'int': 366} |
| `execDaemonWindowPssKb` | {'int': 366} |
| `exitWatchPssKb` | {'int': 366} |
| `kind` | {'str': 366} |
| `memoryTuning` | {'bool': 366} |
| `memoryWatchPssKb` | {'int': 366} |
| `picomPssKb` | {'int': 366} |
| `playwrightServerPssKb` | {'int': 366} |
| `playwrightWorkerPssKb` | {'int': 366} |
| `sandHostPssKb` | {'int': 366} |
| `sessionSyncPssKb` | {'int': 366} |
| `storeFusePssKb` | {'int': 366} |
| `supervisorPssKb` | {'int': 366} |
| `systemdJournaldPssKb` | {'int': 366} |
| `systemdOtherPssKb` | {'int': 366} |
| `trustAnchorsPssKb` | {'int': 366} |
| `uaGovernorPssKb` | {'int': 366} |
| `unrecognizedNodeProcesses` | {'int': 366} |
| `unrecognizedNodePssKb` | {'int': 366} |
| `unrecognizedOtherPssKb` | {'int': 366} |
| `webBotAuthPssKb` | {'int': 366} |
| `websockifyPssKb` | {'int': 366} |
| `windowRouterPssKb` | {'int': 366} |
| `x11vncPssKb` | {'int': 366} |
| `xfcePanelPssKb` | {'int': 366} |
| `xfwm4PssKb` | {'int': 366} |
| `xvfbPssKb` | {'int': 366} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 77} |
| `kind` | {'str': 77} |
| `source` | {'str': 77} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=366 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
