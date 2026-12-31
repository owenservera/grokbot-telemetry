# sandbox_telemetry_parse — 2026-12-31 21:29:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5217357 lines=7442
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3366 |
| `process_role_sample` | 3366 |
| `store_fuse_start` | 698 |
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
| `chromeBrowserPssKb` | {'int': 3366} |
| `chromeGpuPssKb` | {'int': 3366} |
| `chromeOtherPssKb` | {'int': 3366} |
| `chromeProcesses` | {'int': 3366} |
| `chromeProfiles` | {'int': 3366} |
| `chromeRendererMaxPssKb` | {'int': 3366} |
| `chromeRendererPssKb` | {'int': 3366} |
| `chromeRenderers` | {'int': 3366} |
| `chromeTabs` | {'int': 3366} |
| `chromeTabsProbedProfiles` | {'int': 3366} |
| `chromeUtilityPssKb` | {'int': 3366} |
| `desktopPssKb` | {'int': 3366} |
| `hostPssKb` | {'int': 3366} |
| `initMode` | {'str': 3366} |
| `kind` | {'str': 3366} |
| `memAvailableKb` | {'int': 3366} |
| `memTotalKb` | {'int': 3366} |
| `memoryTuning` | {'bool': 3366} |
| `otherPssKb` | {'int': 3366} |
| `processes` | {'int': 3366} |
| `pssFallbackProcesses` | {'int': 3366} |
| `pssShmemKb` | {'int': 3366} |
| `shmemKb` | {'int': 3366} |
| `systemdProcesses` | {'int': 3366} |
| `systemdPssKb` | {'int': 3366} |
| `tmpfsDevShmKb` | {'int': 3366} |
| `tmpfsOtherKb` | {'int': 3366} |
| `tmpfsRunKb` | {'int': 3366} |
| `tmpfsRunUserKb` | {'int': 3366} |
| `tmpfsTailnetKb` | {'int': 3366} |
| `tmpfsTotalUsedKb` | {'int': 3366} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3366} |
| `boundedLogPssKb` | {'int': 3366} |
| `boxNodeOtherPssKb` | {'int': 3366} |
| `boxSystemPssKb` | {'int': 3366} |
| `cookiePersistPssKb` | {'int': 3366} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3366} |
| `desktopOtherPssKb` | {'int': 3366} |
| `egressTunnelPssKb` | {'int': 3366} |
| `execDaemonPrimaryPssKb` | {'int': 3366} |
| `execDaemonWindowProcesses` | {'int': 3366} |
| `execDaemonWindowPssKb` | {'int': 3366} |
| `exitWatchPssKb` | {'int': 3366} |
| `kind` | {'str': 3366} |
| `memoryTuning` | {'bool': 3366} |
| `memoryWatchPssKb` | {'int': 3366} |
| `picomPssKb` | {'int': 3366} |
| `playwrightServerPssKb` | {'int': 3366} |
| `playwrightWorkerPssKb` | {'int': 3366} |
| `sandHostPssKb` | {'int': 3366} |
| `sessionSyncPssKb` | {'int': 3366} |
| `storeFusePssKb` | {'int': 3366} |
| `supervisorPssKb` | {'int': 3366} |
| `systemdJournaldPssKb` | {'int': 3366} |
| `systemdOtherPssKb` | {'int': 3366} |
| `trustAnchorsPssKb` | {'int': 3366} |
| `uaGovernorPssKb` | {'int': 3366} |
| `unrecognizedNodeProcesses` | {'int': 3366} |
| `unrecognizedNodePssKb` | {'int': 3366} |
| `unrecognizedOtherPssKb` | {'int': 3366} |
| `webBotAuthPssKb` | {'int': 3366} |
| `websockifyPssKb` | {'int': 3366} |
| `windowRouterPssKb` | {'int': 3366} |
| `x11vncPssKb` | {'int': 3366} |
| `xfcePanelPssKb` | {'int': 3366} |
| `xfwm4PssKb` | {'int': 3366} |
| `xvfbPssKb` | {'int': 3366} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 698} |
| `kind` | {'str': 698} |
| `source` | {'str': 698} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3366 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
