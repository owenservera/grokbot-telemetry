# sandbox_telemetry_parse — 2026-12-31 19:51:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5108867 lines=7287
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3296 |
| `process_role_sample` | 3296 |
| `store_fuse_start` | 683 |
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
| `chromeBrowserPssKb` | {'int': 3296} |
| `chromeGpuPssKb` | {'int': 3296} |
| `chromeOtherPssKb` | {'int': 3296} |
| `chromeProcesses` | {'int': 3296} |
| `chromeProfiles` | {'int': 3296} |
| `chromeRendererMaxPssKb` | {'int': 3296} |
| `chromeRendererPssKb` | {'int': 3296} |
| `chromeRenderers` | {'int': 3296} |
| `chromeTabs` | {'int': 3296} |
| `chromeTabsProbedProfiles` | {'int': 3296} |
| `chromeUtilityPssKb` | {'int': 3296} |
| `desktopPssKb` | {'int': 3296} |
| `hostPssKb` | {'int': 3296} |
| `initMode` | {'str': 3296} |
| `kind` | {'str': 3296} |
| `memAvailableKb` | {'int': 3296} |
| `memTotalKb` | {'int': 3296} |
| `memoryTuning` | {'bool': 3296} |
| `otherPssKb` | {'int': 3296} |
| `processes` | {'int': 3296} |
| `pssFallbackProcesses` | {'int': 3296} |
| `pssShmemKb` | {'int': 3296} |
| `shmemKb` | {'int': 3296} |
| `systemdProcesses` | {'int': 3296} |
| `systemdPssKb` | {'int': 3296} |
| `tmpfsDevShmKb` | {'int': 3296} |
| `tmpfsOtherKb` | {'int': 3296} |
| `tmpfsRunKb` | {'int': 3296} |
| `tmpfsRunUserKb` | {'int': 3296} |
| `tmpfsTailnetKb` | {'int': 3296} |
| `tmpfsTotalUsedKb` | {'int': 3296} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3296} |
| `boundedLogPssKb` | {'int': 3296} |
| `boxNodeOtherPssKb` | {'int': 3296} |
| `boxSystemPssKb` | {'int': 3296} |
| `cookiePersistPssKb` | {'int': 3296} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3296} |
| `desktopOtherPssKb` | {'int': 3296} |
| `egressTunnelPssKb` | {'int': 3296} |
| `execDaemonPrimaryPssKb` | {'int': 3296} |
| `execDaemonWindowProcesses` | {'int': 3296} |
| `execDaemonWindowPssKb` | {'int': 3296} |
| `exitWatchPssKb` | {'int': 3296} |
| `kind` | {'str': 3296} |
| `memoryTuning` | {'bool': 3296} |
| `memoryWatchPssKb` | {'int': 3296} |
| `picomPssKb` | {'int': 3296} |
| `playwrightServerPssKb` | {'int': 3296} |
| `playwrightWorkerPssKb` | {'int': 3296} |
| `sandHostPssKb` | {'int': 3296} |
| `sessionSyncPssKb` | {'int': 3296} |
| `storeFusePssKb` | {'int': 3296} |
| `supervisorPssKb` | {'int': 3296} |
| `systemdJournaldPssKb` | {'int': 3296} |
| `systemdOtherPssKb` | {'int': 3296} |
| `trustAnchorsPssKb` | {'int': 3296} |
| `uaGovernorPssKb` | {'int': 3296} |
| `unrecognizedNodeProcesses` | {'int': 3296} |
| `unrecognizedNodePssKb` | {'int': 3296} |
| `unrecognizedOtherPssKb` | {'int': 3296} |
| `webBotAuthPssKb` | {'int': 3296} |
| `websockifyPssKb` | {'int': 3296} |
| `windowRouterPssKb` | {'int': 3296} |
| `x11vncPssKb` | {'int': 3296} |
| `xfcePanelPssKb` | {'int': 3296} |
| `xfwm4PssKb` | {'int': 3296} |
| `xvfbPssKb` | {'int': 3296} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 683} |
| `kind` | {'str': 683} |
| `source` | {'str': 683} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3296 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
