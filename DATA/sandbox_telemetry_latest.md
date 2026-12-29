# sandbox_telemetry_parse — 2026-12-30 00:39:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2303737 lines=3273
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1487 |
| `process_role_sample` | 1487 |
| `store_fuse_start` | 291 |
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
| `chromeBrowserPssKb` | {'int': 1487} |
| `chromeGpuPssKb` | {'int': 1487} |
| `chromeOtherPssKb` | {'int': 1487} |
| `chromeProcesses` | {'int': 1487} |
| `chromeProfiles` | {'int': 1487} |
| `chromeRendererMaxPssKb` | {'int': 1487} |
| `chromeRendererPssKb` | {'int': 1487} |
| `chromeRenderers` | {'int': 1487} |
| `chromeTabs` | {'int': 1487} |
| `chromeTabsProbedProfiles` | {'int': 1487} |
| `chromeUtilityPssKb` | {'int': 1487} |
| `desktopPssKb` | {'int': 1487} |
| `hostPssKb` | {'int': 1487} |
| `initMode` | {'str': 1487} |
| `kind` | {'str': 1487} |
| `memAvailableKb` | {'int': 1487} |
| `memTotalKb` | {'int': 1487} |
| `memoryTuning` | {'bool': 1487} |
| `otherPssKb` | {'int': 1487} |
| `processes` | {'int': 1487} |
| `pssFallbackProcesses` | {'int': 1487} |
| `pssShmemKb` | {'int': 1487} |
| `shmemKb` | {'int': 1487} |
| `systemdProcesses` | {'int': 1487} |
| `systemdPssKb` | {'int': 1487} |
| `tmpfsDevShmKb` | {'int': 1487} |
| `tmpfsOtherKb` | {'int': 1487} |
| `tmpfsRunKb` | {'int': 1487} |
| `tmpfsRunUserKb` | {'int': 1487} |
| `tmpfsTailnetKb` | {'int': 1487} |
| `tmpfsTotalUsedKb` | {'int': 1487} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1487} |
| `boundedLogPssKb` | {'int': 1487} |
| `boxNodeOtherPssKb` | {'int': 1487} |
| `boxSystemPssKb` | {'int': 1487} |
| `cookiePersistPssKb` | {'int': 1487} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1487} |
| `desktopOtherPssKb` | {'int': 1487} |
| `egressTunnelPssKb` | {'int': 1487} |
| `execDaemonPrimaryPssKb` | {'int': 1487} |
| `execDaemonWindowProcesses` | {'int': 1487} |
| `execDaemonWindowPssKb` | {'int': 1487} |
| `exitWatchPssKb` | {'int': 1487} |
| `kind` | {'str': 1487} |
| `memoryTuning` | {'bool': 1487} |
| `memoryWatchPssKb` | {'int': 1487} |
| `picomPssKb` | {'int': 1487} |
| `playwrightServerPssKb` | {'int': 1487} |
| `playwrightWorkerPssKb` | {'int': 1487} |
| `sandHostPssKb` | {'int': 1487} |
| `sessionSyncPssKb` | {'int': 1487} |
| `storeFusePssKb` | {'int': 1487} |
| `supervisorPssKb` | {'int': 1487} |
| `systemdJournaldPssKb` | {'int': 1487} |
| `systemdOtherPssKb` | {'int': 1487} |
| `trustAnchorsPssKb` | {'int': 1487} |
| `uaGovernorPssKb` | {'int': 1487} |
| `unrecognizedNodeProcesses` | {'int': 1487} |
| `unrecognizedNodePssKb` | {'int': 1487} |
| `unrecognizedOtherPssKb` | {'int': 1487} |
| `webBotAuthPssKb` | {'int': 1487} |
| `websockifyPssKb` | {'int': 1487} |
| `windowRouterPssKb` | {'int': 1487} |
| `x11vncPssKb` | {'int': 1487} |
| `xfcePanelPssKb` | {'int': 1487} |
| `xfwm4PssKb` | {'int': 1487} |
| `xvfbPssKb` | {'int': 1487} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 291} |
| `kind` | {'str': 291} |
| `source` | {'str': 291} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1487 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
