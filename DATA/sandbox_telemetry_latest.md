# sandbox_telemetry_parse — 2026-12-30 22:56:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3780625 lines=5375
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2440 |
| `process_role_sample` | 2440 |
| `store_fuse_start` | 483 |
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
| `chromeBrowserPssKb` | {'int': 2440} |
| `chromeGpuPssKb` | {'int': 2440} |
| `chromeOtherPssKb` | {'int': 2440} |
| `chromeProcesses` | {'int': 2440} |
| `chromeProfiles` | {'int': 2440} |
| `chromeRendererMaxPssKb` | {'int': 2440} |
| `chromeRendererPssKb` | {'int': 2440} |
| `chromeRenderers` | {'int': 2440} |
| `chromeTabs` | {'int': 2440} |
| `chromeTabsProbedProfiles` | {'int': 2440} |
| `chromeUtilityPssKb` | {'int': 2440} |
| `desktopPssKb` | {'int': 2440} |
| `hostPssKb` | {'int': 2440} |
| `initMode` | {'str': 2440} |
| `kind` | {'str': 2440} |
| `memAvailableKb` | {'int': 2440} |
| `memTotalKb` | {'int': 2440} |
| `memoryTuning` | {'bool': 2440} |
| `otherPssKb` | {'int': 2440} |
| `processes` | {'int': 2440} |
| `pssFallbackProcesses` | {'int': 2440} |
| `pssShmemKb` | {'int': 2440} |
| `shmemKb` | {'int': 2440} |
| `systemdProcesses` | {'int': 2440} |
| `systemdPssKb` | {'int': 2440} |
| `tmpfsDevShmKb` | {'int': 2440} |
| `tmpfsOtherKb` | {'int': 2440} |
| `tmpfsRunKb` | {'int': 2440} |
| `tmpfsRunUserKb` | {'int': 2440} |
| `tmpfsTailnetKb` | {'int': 2440} |
| `tmpfsTotalUsedKb` | {'int': 2440} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2440} |
| `boundedLogPssKb` | {'int': 2440} |
| `boxNodeOtherPssKb` | {'int': 2440} |
| `boxSystemPssKb` | {'int': 2440} |
| `cookiePersistPssKb` | {'int': 2440} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2440} |
| `desktopOtherPssKb` | {'int': 2440} |
| `egressTunnelPssKb` | {'int': 2440} |
| `execDaemonPrimaryPssKb` | {'int': 2440} |
| `execDaemonWindowProcesses` | {'int': 2440} |
| `execDaemonWindowPssKb` | {'int': 2440} |
| `exitWatchPssKb` | {'int': 2440} |
| `kind` | {'str': 2440} |
| `memoryTuning` | {'bool': 2440} |
| `memoryWatchPssKb` | {'int': 2440} |
| `picomPssKb` | {'int': 2440} |
| `playwrightServerPssKb` | {'int': 2440} |
| `playwrightWorkerPssKb` | {'int': 2440} |
| `sandHostPssKb` | {'int': 2440} |
| `sessionSyncPssKb` | {'int': 2440} |
| `storeFusePssKb` | {'int': 2440} |
| `supervisorPssKb` | {'int': 2440} |
| `systemdJournaldPssKb` | {'int': 2440} |
| `systemdOtherPssKb` | {'int': 2440} |
| `trustAnchorsPssKb` | {'int': 2440} |
| `uaGovernorPssKb` | {'int': 2440} |
| `unrecognizedNodeProcesses` | {'int': 2440} |
| `unrecognizedNodePssKb` | {'int': 2440} |
| `unrecognizedOtherPssKb` | {'int': 2440} |
| `webBotAuthPssKb` | {'int': 2440} |
| `websockifyPssKb` | {'int': 2440} |
| `windowRouterPssKb` | {'int': 2440} |
| `x11vncPssKb` | {'int': 2440} |
| `xfcePanelPssKb` | {'int': 2440} |
| `xfwm4PssKb` | {'int': 2440} |
| `xvfbPssKb` | {'int': 2440} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 483} |
| `kind` | {'str': 483} |
| `source` | {'str': 483} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2440 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
