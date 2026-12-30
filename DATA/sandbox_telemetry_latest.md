# sandbox_telemetry_parse — 2026-12-30 09:04:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2865611 lines=4065
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1850 |
| `process_role_sample` | 1850 |
| `store_fuse_start` | 357 |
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
| `chromeBrowserPssKb` | {'int': 1850} |
| `chromeGpuPssKb` | {'int': 1850} |
| `chromeOtherPssKb` | {'int': 1850} |
| `chromeProcesses` | {'int': 1850} |
| `chromeProfiles` | {'int': 1850} |
| `chromeRendererMaxPssKb` | {'int': 1850} |
| `chromeRendererPssKb` | {'int': 1850} |
| `chromeRenderers` | {'int': 1850} |
| `chromeTabs` | {'int': 1850} |
| `chromeTabsProbedProfiles` | {'int': 1850} |
| `chromeUtilityPssKb` | {'int': 1850} |
| `desktopPssKb` | {'int': 1850} |
| `hostPssKb` | {'int': 1850} |
| `initMode` | {'str': 1850} |
| `kind` | {'str': 1850} |
| `memAvailableKb` | {'int': 1850} |
| `memTotalKb` | {'int': 1850} |
| `memoryTuning` | {'bool': 1850} |
| `otherPssKb` | {'int': 1850} |
| `processes` | {'int': 1850} |
| `pssFallbackProcesses` | {'int': 1850} |
| `pssShmemKb` | {'int': 1850} |
| `shmemKb` | {'int': 1850} |
| `systemdProcesses` | {'int': 1850} |
| `systemdPssKb` | {'int': 1850} |
| `tmpfsDevShmKb` | {'int': 1850} |
| `tmpfsOtherKb` | {'int': 1850} |
| `tmpfsRunKb` | {'int': 1850} |
| `tmpfsRunUserKb` | {'int': 1850} |
| `tmpfsTailnetKb` | {'int': 1850} |
| `tmpfsTotalUsedKb` | {'int': 1850} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1850} |
| `boundedLogPssKb` | {'int': 1850} |
| `boxNodeOtherPssKb` | {'int': 1850} |
| `boxSystemPssKb` | {'int': 1850} |
| `cookiePersistPssKb` | {'int': 1850} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1850} |
| `desktopOtherPssKb` | {'int': 1850} |
| `egressTunnelPssKb` | {'int': 1850} |
| `execDaemonPrimaryPssKb` | {'int': 1850} |
| `execDaemonWindowProcesses` | {'int': 1850} |
| `execDaemonWindowPssKb` | {'int': 1850} |
| `exitWatchPssKb` | {'int': 1850} |
| `kind` | {'str': 1850} |
| `memoryTuning` | {'bool': 1850} |
| `memoryWatchPssKb` | {'int': 1850} |
| `picomPssKb` | {'int': 1850} |
| `playwrightServerPssKb` | {'int': 1850} |
| `playwrightWorkerPssKb` | {'int': 1850} |
| `sandHostPssKb` | {'int': 1850} |
| `sessionSyncPssKb` | {'int': 1850} |
| `storeFusePssKb` | {'int': 1850} |
| `supervisorPssKb` | {'int': 1850} |
| `systemdJournaldPssKb` | {'int': 1850} |
| `systemdOtherPssKb` | {'int': 1850} |
| `trustAnchorsPssKb` | {'int': 1850} |
| `uaGovernorPssKb` | {'int': 1850} |
| `unrecognizedNodeProcesses` | {'int': 1850} |
| `unrecognizedNodePssKb` | {'int': 1850} |
| `unrecognizedOtherPssKb` | {'int': 1850} |
| `webBotAuthPssKb` | {'int': 1850} |
| `websockifyPssKb` | {'int': 1850} |
| `windowRouterPssKb` | {'int': 1850} |
| `x11vncPssKb` | {'int': 1850} |
| `xfcePanelPssKb` | {'int': 1850} |
| `xfwm4PssKb` | {'int': 1850} |
| `xvfbPssKb` | {'int': 1850} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 357} |
| `kind` | {'str': 357} |
| `source` | {'str': 357} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1850 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
