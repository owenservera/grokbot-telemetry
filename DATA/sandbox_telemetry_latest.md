# sandbox_telemetry_parse — 2026-12-31 21:02:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5187921 lines=7400
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3347 |
| `process_role_sample` | 3347 |
| `store_fuse_start` | 694 |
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
| `chromeBrowserPssKb` | {'int': 3347} |
| `chromeGpuPssKb` | {'int': 3347} |
| `chromeOtherPssKb` | {'int': 3347} |
| `chromeProcesses` | {'int': 3347} |
| `chromeProfiles` | {'int': 3347} |
| `chromeRendererMaxPssKb` | {'int': 3347} |
| `chromeRendererPssKb` | {'int': 3347} |
| `chromeRenderers` | {'int': 3347} |
| `chromeTabs` | {'int': 3347} |
| `chromeTabsProbedProfiles` | {'int': 3347} |
| `chromeUtilityPssKb` | {'int': 3347} |
| `desktopPssKb` | {'int': 3347} |
| `hostPssKb` | {'int': 3347} |
| `initMode` | {'str': 3347} |
| `kind` | {'str': 3347} |
| `memAvailableKb` | {'int': 3347} |
| `memTotalKb` | {'int': 3347} |
| `memoryTuning` | {'bool': 3347} |
| `otherPssKb` | {'int': 3347} |
| `processes` | {'int': 3347} |
| `pssFallbackProcesses` | {'int': 3347} |
| `pssShmemKb` | {'int': 3347} |
| `shmemKb` | {'int': 3347} |
| `systemdProcesses` | {'int': 3347} |
| `systemdPssKb` | {'int': 3347} |
| `tmpfsDevShmKb` | {'int': 3347} |
| `tmpfsOtherKb` | {'int': 3347} |
| `tmpfsRunKb` | {'int': 3347} |
| `tmpfsRunUserKb` | {'int': 3347} |
| `tmpfsTailnetKb` | {'int': 3347} |
| `tmpfsTotalUsedKb` | {'int': 3347} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3347} |
| `boundedLogPssKb` | {'int': 3347} |
| `boxNodeOtherPssKb` | {'int': 3347} |
| `boxSystemPssKb` | {'int': 3347} |
| `cookiePersistPssKb` | {'int': 3347} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3347} |
| `desktopOtherPssKb` | {'int': 3347} |
| `egressTunnelPssKb` | {'int': 3347} |
| `execDaemonPrimaryPssKb` | {'int': 3347} |
| `execDaemonWindowProcesses` | {'int': 3347} |
| `execDaemonWindowPssKb` | {'int': 3347} |
| `exitWatchPssKb` | {'int': 3347} |
| `kind` | {'str': 3347} |
| `memoryTuning` | {'bool': 3347} |
| `memoryWatchPssKb` | {'int': 3347} |
| `picomPssKb` | {'int': 3347} |
| `playwrightServerPssKb` | {'int': 3347} |
| `playwrightWorkerPssKb` | {'int': 3347} |
| `sandHostPssKb` | {'int': 3347} |
| `sessionSyncPssKb` | {'int': 3347} |
| `storeFusePssKb` | {'int': 3347} |
| `supervisorPssKb` | {'int': 3347} |
| `systemdJournaldPssKb` | {'int': 3347} |
| `systemdOtherPssKb` | {'int': 3347} |
| `trustAnchorsPssKb` | {'int': 3347} |
| `uaGovernorPssKb` | {'int': 3347} |
| `unrecognizedNodeProcesses` | {'int': 3347} |
| `unrecognizedNodePssKb` | {'int': 3347} |
| `unrecognizedOtherPssKb` | {'int': 3347} |
| `webBotAuthPssKb` | {'int': 3347} |
| `websockifyPssKb` | {'int': 3347} |
| `windowRouterPssKb` | {'int': 3347} |
| `x11vncPssKb` | {'int': 3347} |
| `xfcePanelPssKb` | {'int': 3347} |
| `xfwm4PssKb` | {'int': 3347} |
| `xvfbPssKb` | {'int': 3347} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 694} |
| `kind` | {'str': 694} |
| `source` | {'str': 694} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3347 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
