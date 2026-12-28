# sandbox_telemetry_parse — 2026-12-28 21:35:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=487372 lines=703
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 314 |
| `process_role_sample` | 314 |
| `store_fuse_start` | 67 |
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
| `chromeBrowserPssKb` | {'int': 314} |
| `chromeGpuPssKb` | {'int': 314} |
| `chromeOtherPssKb` | {'int': 314} |
| `chromeProcesses` | {'int': 314} |
| `chromeProfiles` | {'int': 314} |
| `chromeRendererMaxPssKb` | {'int': 314} |
| `chromeRendererPssKb` | {'int': 314} |
| `chromeRenderers` | {'int': 314} |
| `chromeTabs` | {'int': 314} |
| `chromeTabsProbedProfiles` | {'int': 314} |
| `chromeUtilityPssKb` | {'int': 314} |
| `desktopPssKb` | {'int': 314} |
| `hostPssKb` | {'int': 314} |
| `initMode` | {'str': 314} |
| `kind` | {'str': 314} |
| `memAvailableKb` | {'int': 314} |
| `memTotalKb` | {'int': 314} |
| `memoryTuning` | {'bool': 314} |
| `otherPssKb` | {'int': 314} |
| `processes` | {'int': 314} |
| `pssFallbackProcesses` | {'int': 314} |
| `pssShmemKb` | {'int': 314} |
| `shmemKb` | {'int': 314} |
| `systemdProcesses` | {'int': 314} |
| `systemdPssKb` | {'int': 314} |
| `tmpfsDevShmKb` | {'int': 314} |
| `tmpfsOtherKb` | {'int': 314} |
| `tmpfsRunKb` | {'int': 314} |
| `tmpfsRunUserKb` | {'int': 314} |
| `tmpfsTailnetKb` | {'int': 314} |
| `tmpfsTotalUsedKb` | {'int': 314} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 314} |
| `boundedLogPssKb` | {'int': 314} |
| `boxNodeOtherPssKb` | {'int': 314} |
| `boxSystemPssKb` | {'int': 314} |
| `cookiePersistPssKb` | {'int': 314} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 314} |
| `desktopOtherPssKb` | {'int': 314} |
| `egressTunnelPssKb` | {'int': 314} |
| `execDaemonPrimaryPssKb` | {'int': 314} |
| `execDaemonWindowProcesses` | {'int': 314} |
| `execDaemonWindowPssKb` | {'int': 314} |
| `exitWatchPssKb` | {'int': 314} |
| `kind` | {'str': 314} |
| `memoryTuning` | {'bool': 314} |
| `memoryWatchPssKb` | {'int': 314} |
| `picomPssKb` | {'int': 314} |
| `playwrightServerPssKb` | {'int': 314} |
| `playwrightWorkerPssKb` | {'int': 314} |
| `sandHostPssKb` | {'int': 314} |
| `sessionSyncPssKb` | {'int': 314} |
| `storeFusePssKb` | {'int': 314} |
| `supervisorPssKb` | {'int': 314} |
| `systemdJournaldPssKb` | {'int': 314} |
| `systemdOtherPssKb` | {'int': 314} |
| `trustAnchorsPssKb` | {'int': 314} |
| `uaGovernorPssKb` | {'int': 314} |
| `unrecognizedNodeProcesses` | {'int': 314} |
| `unrecognizedNodePssKb` | {'int': 314} |
| `unrecognizedOtherPssKb` | {'int': 314} |
| `webBotAuthPssKb` | {'int': 314} |
| `websockifyPssKb` | {'int': 314} |
| `windowRouterPssKb` | {'int': 314} |
| `x11vncPssKb` | {'int': 314} |
| `xfcePanelPssKb` | {'int': 314} |
| `xfwm4PssKb` | {'int': 314} |
| `xvfbPssKb` | {'int': 314} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 67} |
| `kind` | {'str': 67} |
| `source` | {'str': 67} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=314 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
