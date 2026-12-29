# sandbox_telemetry_parse — 2026-12-29 01:20:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=755280 lines=1080
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 487 |
| `process_role_sample` | 487 |
| `store_fuse_start` | 98 |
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
| `chromeBrowserPssKb` | {'int': 487} |
| `chromeGpuPssKb` | {'int': 487} |
| `chromeOtherPssKb` | {'int': 487} |
| `chromeProcesses` | {'int': 487} |
| `chromeProfiles` | {'int': 487} |
| `chromeRendererMaxPssKb` | {'int': 487} |
| `chromeRendererPssKb` | {'int': 487} |
| `chromeRenderers` | {'int': 487} |
| `chromeTabs` | {'int': 487} |
| `chromeTabsProbedProfiles` | {'int': 487} |
| `chromeUtilityPssKb` | {'int': 487} |
| `desktopPssKb` | {'int': 487} |
| `hostPssKb` | {'int': 487} |
| `initMode` | {'str': 487} |
| `kind` | {'str': 487} |
| `memAvailableKb` | {'int': 487} |
| `memTotalKb` | {'int': 487} |
| `memoryTuning` | {'bool': 487} |
| `otherPssKb` | {'int': 487} |
| `processes` | {'int': 487} |
| `pssFallbackProcesses` | {'int': 487} |
| `pssShmemKb` | {'int': 487} |
| `shmemKb` | {'int': 487} |
| `systemdProcesses` | {'int': 487} |
| `systemdPssKb` | {'int': 487} |
| `tmpfsDevShmKb` | {'int': 487} |
| `tmpfsOtherKb` | {'int': 487} |
| `tmpfsRunKb` | {'int': 487} |
| `tmpfsRunUserKb` | {'int': 487} |
| `tmpfsTailnetKb` | {'int': 487} |
| `tmpfsTotalUsedKb` | {'int': 487} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 487} |
| `boundedLogPssKb` | {'int': 487} |
| `boxNodeOtherPssKb` | {'int': 487} |
| `boxSystemPssKb` | {'int': 487} |
| `cookiePersistPssKb` | {'int': 487} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 487} |
| `desktopOtherPssKb` | {'int': 487} |
| `egressTunnelPssKb` | {'int': 487} |
| `execDaemonPrimaryPssKb` | {'int': 487} |
| `execDaemonWindowProcesses` | {'int': 487} |
| `execDaemonWindowPssKb` | {'int': 487} |
| `exitWatchPssKb` | {'int': 487} |
| `kind` | {'str': 487} |
| `memoryTuning` | {'bool': 487} |
| `memoryWatchPssKb` | {'int': 487} |
| `picomPssKb` | {'int': 487} |
| `playwrightServerPssKb` | {'int': 487} |
| `playwrightWorkerPssKb` | {'int': 487} |
| `sandHostPssKb` | {'int': 487} |
| `sessionSyncPssKb` | {'int': 487} |
| `storeFusePssKb` | {'int': 487} |
| `supervisorPssKb` | {'int': 487} |
| `systemdJournaldPssKb` | {'int': 487} |
| `systemdOtherPssKb` | {'int': 487} |
| `trustAnchorsPssKb` | {'int': 487} |
| `uaGovernorPssKb` | {'int': 487} |
| `unrecognizedNodeProcesses` | {'int': 487} |
| `unrecognizedNodePssKb` | {'int': 487} |
| `unrecognizedOtherPssKb` | {'int': 487} |
| `webBotAuthPssKb` | {'int': 487} |
| `websockifyPssKb` | {'int': 487} |
| `windowRouterPssKb` | {'int': 487} |
| `x11vncPssKb` | {'int': 487} |
| `xfcePanelPssKb` | {'int': 487} |
| `xfwm4PssKb` | {'int': 487} |
| `xvfbPssKb` | {'int': 487} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 98} |
| `kind` | {'str': 98} |
| `source` | {'str': 98} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=487 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
