# sandbox_telemetry_parse — 2026-12-28 22:05:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=516820 lines=745
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 333 |
| `process_role_sample` | 333 |
| `store_fuse_start` | 71 |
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
| `chromeBrowserPssKb` | {'int': 333} |
| `chromeGpuPssKb` | {'int': 333} |
| `chromeOtherPssKb` | {'int': 333} |
| `chromeProcesses` | {'int': 333} |
| `chromeProfiles` | {'int': 333} |
| `chromeRendererMaxPssKb` | {'int': 333} |
| `chromeRendererPssKb` | {'int': 333} |
| `chromeRenderers` | {'int': 333} |
| `chromeTabs` | {'int': 333} |
| `chromeTabsProbedProfiles` | {'int': 333} |
| `chromeUtilityPssKb` | {'int': 333} |
| `desktopPssKb` | {'int': 333} |
| `hostPssKb` | {'int': 333} |
| `initMode` | {'str': 333} |
| `kind` | {'str': 333} |
| `memAvailableKb` | {'int': 333} |
| `memTotalKb` | {'int': 333} |
| `memoryTuning` | {'bool': 333} |
| `otherPssKb` | {'int': 333} |
| `processes` | {'int': 333} |
| `pssFallbackProcesses` | {'int': 333} |
| `pssShmemKb` | {'int': 333} |
| `shmemKb` | {'int': 333} |
| `systemdProcesses` | {'int': 333} |
| `systemdPssKb` | {'int': 333} |
| `tmpfsDevShmKb` | {'int': 333} |
| `tmpfsOtherKb` | {'int': 333} |
| `tmpfsRunKb` | {'int': 333} |
| `tmpfsRunUserKb` | {'int': 333} |
| `tmpfsTailnetKb` | {'int': 333} |
| `tmpfsTotalUsedKb` | {'int': 333} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 333} |
| `boundedLogPssKb` | {'int': 333} |
| `boxNodeOtherPssKb` | {'int': 333} |
| `boxSystemPssKb` | {'int': 333} |
| `cookiePersistPssKb` | {'int': 333} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 333} |
| `desktopOtherPssKb` | {'int': 333} |
| `egressTunnelPssKb` | {'int': 333} |
| `execDaemonPrimaryPssKb` | {'int': 333} |
| `execDaemonWindowProcesses` | {'int': 333} |
| `execDaemonWindowPssKb` | {'int': 333} |
| `exitWatchPssKb` | {'int': 333} |
| `kind` | {'str': 333} |
| `memoryTuning` | {'bool': 333} |
| `memoryWatchPssKb` | {'int': 333} |
| `picomPssKb` | {'int': 333} |
| `playwrightServerPssKb` | {'int': 333} |
| `playwrightWorkerPssKb` | {'int': 333} |
| `sandHostPssKb` | {'int': 333} |
| `sessionSyncPssKb` | {'int': 333} |
| `storeFusePssKb` | {'int': 333} |
| `supervisorPssKb` | {'int': 333} |
| `systemdJournaldPssKb` | {'int': 333} |
| `systemdOtherPssKb` | {'int': 333} |
| `trustAnchorsPssKb` | {'int': 333} |
| `uaGovernorPssKb` | {'int': 333} |
| `unrecognizedNodeProcesses` | {'int': 333} |
| `unrecognizedNodePssKb` | {'int': 333} |
| `unrecognizedOtherPssKb` | {'int': 333} |
| `webBotAuthPssKb` | {'int': 333} |
| `websockifyPssKb` | {'int': 333} |
| `windowRouterPssKb` | {'int': 333} |
| `x11vncPssKb` | {'int': 333} |
| `xfcePanelPssKb` | {'int': 333} |
| `xfwm4PssKb` | {'int': 333} |
| `xvfbPssKb` | {'int': 333} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 71} |
| `kind` | {'str': 71} |
| `source` | {'str': 71} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=333 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
