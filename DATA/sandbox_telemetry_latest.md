# sandbox_telemetry_parse — 2026-12-31 11:13:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4571165 lines=6503
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2950 |
| `process_role_sample` | 2950 |
| `store_fuse_start` | 591 |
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
| `chromeBrowserPssKb` | {'int': 2950} |
| `chromeGpuPssKb` | {'int': 2950} |
| `chromeOtherPssKb` | {'int': 2950} |
| `chromeProcesses` | {'int': 2950} |
| `chromeProfiles` | {'int': 2950} |
| `chromeRendererMaxPssKb` | {'int': 2950} |
| `chromeRendererPssKb` | {'int': 2950} |
| `chromeRenderers` | {'int': 2950} |
| `chromeTabs` | {'int': 2950} |
| `chromeTabsProbedProfiles` | {'int': 2950} |
| `chromeUtilityPssKb` | {'int': 2950} |
| `desktopPssKb` | {'int': 2950} |
| `hostPssKb` | {'int': 2950} |
| `initMode` | {'str': 2950} |
| `kind` | {'str': 2950} |
| `memAvailableKb` | {'int': 2950} |
| `memTotalKb` | {'int': 2950} |
| `memoryTuning` | {'bool': 2950} |
| `otherPssKb` | {'int': 2950} |
| `processes` | {'int': 2950} |
| `pssFallbackProcesses` | {'int': 2950} |
| `pssShmemKb` | {'int': 2950} |
| `shmemKb` | {'int': 2950} |
| `systemdProcesses` | {'int': 2950} |
| `systemdPssKb` | {'int': 2950} |
| `tmpfsDevShmKb` | {'int': 2950} |
| `tmpfsOtherKb` | {'int': 2950} |
| `tmpfsRunKb` | {'int': 2950} |
| `tmpfsRunUserKb` | {'int': 2950} |
| `tmpfsTailnetKb` | {'int': 2950} |
| `tmpfsTotalUsedKb` | {'int': 2950} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2950} |
| `boundedLogPssKb` | {'int': 2950} |
| `boxNodeOtherPssKb` | {'int': 2950} |
| `boxSystemPssKb` | {'int': 2950} |
| `cookiePersistPssKb` | {'int': 2950} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2950} |
| `desktopOtherPssKb` | {'int': 2950} |
| `egressTunnelPssKb` | {'int': 2950} |
| `execDaemonPrimaryPssKb` | {'int': 2950} |
| `execDaemonWindowProcesses` | {'int': 2950} |
| `execDaemonWindowPssKb` | {'int': 2950} |
| `exitWatchPssKb` | {'int': 2950} |
| `kind` | {'str': 2950} |
| `memoryTuning` | {'bool': 2950} |
| `memoryWatchPssKb` | {'int': 2950} |
| `picomPssKb` | {'int': 2950} |
| `playwrightServerPssKb` | {'int': 2950} |
| `playwrightWorkerPssKb` | {'int': 2950} |
| `sandHostPssKb` | {'int': 2950} |
| `sessionSyncPssKb` | {'int': 2950} |
| `storeFusePssKb` | {'int': 2950} |
| `supervisorPssKb` | {'int': 2950} |
| `systemdJournaldPssKb` | {'int': 2950} |
| `systemdOtherPssKb` | {'int': 2950} |
| `trustAnchorsPssKb` | {'int': 2950} |
| `uaGovernorPssKb` | {'int': 2950} |
| `unrecognizedNodeProcesses` | {'int': 2950} |
| `unrecognizedNodePssKb` | {'int': 2950} |
| `unrecognizedOtherPssKb` | {'int': 2950} |
| `webBotAuthPssKb` | {'int': 2950} |
| `websockifyPssKb` | {'int': 2950} |
| `windowRouterPssKb` | {'int': 2950} |
| `x11vncPssKb` | {'int': 2950} |
| `xfcePanelPssKb` | {'int': 2950} |
| `xfwm4PssKb` | {'int': 2950} |
| `xvfbPssKb` | {'int': 2950} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 591} |
| `kind` | {'str': 591} |
| `source` | {'str': 591} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2950 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
