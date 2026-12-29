# sandbox_telemetry_parse — 2026-12-29 20:31:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2032720 lines=2889
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1312 |
| `process_role_sample` | 1312 |
| `store_fuse_start` | 257 |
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
| `chromeBrowserPssKb` | {'int': 1312} |
| `chromeGpuPssKb` | {'int': 1312} |
| `chromeOtherPssKb` | {'int': 1312} |
| `chromeProcesses` | {'int': 1312} |
| `chromeProfiles` | {'int': 1312} |
| `chromeRendererMaxPssKb` | {'int': 1312} |
| `chromeRendererPssKb` | {'int': 1312} |
| `chromeRenderers` | {'int': 1312} |
| `chromeTabs` | {'int': 1312} |
| `chromeTabsProbedProfiles` | {'int': 1312} |
| `chromeUtilityPssKb` | {'int': 1312} |
| `desktopPssKb` | {'int': 1312} |
| `hostPssKb` | {'int': 1312} |
| `initMode` | {'str': 1312} |
| `kind` | {'str': 1312} |
| `memAvailableKb` | {'int': 1312} |
| `memTotalKb` | {'int': 1312} |
| `memoryTuning` | {'bool': 1312} |
| `otherPssKb` | {'int': 1312} |
| `processes` | {'int': 1312} |
| `pssFallbackProcesses` | {'int': 1312} |
| `pssShmemKb` | {'int': 1312} |
| `shmemKb` | {'int': 1312} |
| `systemdProcesses` | {'int': 1312} |
| `systemdPssKb` | {'int': 1312} |
| `tmpfsDevShmKb` | {'int': 1312} |
| `tmpfsOtherKb` | {'int': 1312} |
| `tmpfsRunKb` | {'int': 1312} |
| `tmpfsRunUserKb` | {'int': 1312} |
| `tmpfsTailnetKb` | {'int': 1312} |
| `tmpfsTotalUsedKb` | {'int': 1312} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1312} |
| `boundedLogPssKb` | {'int': 1312} |
| `boxNodeOtherPssKb` | {'int': 1312} |
| `boxSystemPssKb` | {'int': 1312} |
| `cookiePersistPssKb` | {'int': 1312} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1312} |
| `desktopOtherPssKb` | {'int': 1312} |
| `egressTunnelPssKb` | {'int': 1312} |
| `execDaemonPrimaryPssKb` | {'int': 1312} |
| `execDaemonWindowProcesses` | {'int': 1312} |
| `execDaemonWindowPssKb` | {'int': 1312} |
| `exitWatchPssKb` | {'int': 1312} |
| `kind` | {'str': 1312} |
| `memoryTuning` | {'bool': 1312} |
| `memoryWatchPssKb` | {'int': 1312} |
| `picomPssKb` | {'int': 1312} |
| `playwrightServerPssKb` | {'int': 1312} |
| `playwrightWorkerPssKb` | {'int': 1312} |
| `sandHostPssKb` | {'int': 1312} |
| `sessionSyncPssKb` | {'int': 1312} |
| `storeFusePssKb` | {'int': 1312} |
| `supervisorPssKb` | {'int': 1312} |
| `systemdJournaldPssKb` | {'int': 1312} |
| `systemdOtherPssKb` | {'int': 1312} |
| `trustAnchorsPssKb` | {'int': 1312} |
| `uaGovernorPssKb` | {'int': 1312} |
| `unrecognizedNodeProcesses` | {'int': 1312} |
| `unrecognizedNodePssKb` | {'int': 1312} |
| `unrecognizedOtherPssKb` | {'int': 1312} |
| `webBotAuthPssKb` | {'int': 1312} |
| `websockifyPssKb` | {'int': 1312} |
| `windowRouterPssKb` | {'int': 1312} |
| `x11vncPssKb` | {'int': 1312} |
| `xfcePanelPssKb` | {'int': 1312} |
| `xfwm4PssKb` | {'int': 1312} |
| `xvfbPssKb` | {'int': 1312} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 257} |
| `kind` | {'str': 257} |
| `source` | {'str': 257} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1312 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
