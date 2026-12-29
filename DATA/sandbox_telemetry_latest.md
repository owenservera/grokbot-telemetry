# sandbox_telemetry_parse — 2026-12-29 20:34:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2035790 lines=2893
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1314 |
| `process_role_sample` | 1314 |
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
| `chromeBrowserPssKb` | {'int': 1314} |
| `chromeGpuPssKb` | {'int': 1314} |
| `chromeOtherPssKb` | {'int': 1314} |
| `chromeProcesses` | {'int': 1314} |
| `chromeProfiles` | {'int': 1314} |
| `chromeRendererMaxPssKb` | {'int': 1314} |
| `chromeRendererPssKb` | {'int': 1314} |
| `chromeRenderers` | {'int': 1314} |
| `chromeTabs` | {'int': 1314} |
| `chromeTabsProbedProfiles` | {'int': 1314} |
| `chromeUtilityPssKb` | {'int': 1314} |
| `desktopPssKb` | {'int': 1314} |
| `hostPssKb` | {'int': 1314} |
| `initMode` | {'str': 1314} |
| `kind` | {'str': 1314} |
| `memAvailableKb` | {'int': 1314} |
| `memTotalKb` | {'int': 1314} |
| `memoryTuning` | {'bool': 1314} |
| `otherPssKb` | {'int': 1314} |
| `processes` | {'int': 1314} |
| `pssFallbackProcesses` | {'int': 1314} |
| `pssShmemKb` | {'int': 1314} |
| `shmemKb` | {'int': 1314} |
| `systemdProcesses` | {'int': 1314} |
| `systemdPssKb` | {'int': 1314} |
| `tmpfsDevShmKb` | {'int': 1314} |
| `tmpfsOtherKb` | {'int': 1314} |
| `tmpfsRunKb` | {'int': 1314} |
| `tmpfsRunUserKb` | {'int': 1314} |
| `tmpfsTailnetKb` | {'int': 1314} |
| `tmpfsTotalUsedKb` | {'int': 1314} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1314} |
| `boundedLogPssKb` | {'int': 1314} |
| `boxNodeOtherPssKb` | {'int': 1314} |
| `boxSystemPssKb` | {'int': 1314} |
| `cookiePersistPssKb` | {'int': 1314} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1314} |
| `desktopOtherPssKb` | {'int': 1314} |
| `egressTunnelPssKb` | {'int': 1314} |
| `execDaemonPrimaryPssKb` | {'int': 1314} |
| `execDaemonWindowProcesses` | {'int': 1314} |
| `execDaemonWindowPssKb` | {'int': 1314} |
| `exitWatchPssKb` | {'int': 1314} |
| `kind` | {'str': 1314} |
| `memoryTuning` | {'bool': 1314} |
| `memoryWatchPssKb` | {'int': 1314} |
| `picomPssKb` | {'int': 1314} |
| `playwrightServerPssKb` | {'int': 1314} |
| `playwrightWorkerPssKb` | {'int': 1314} |
| `sandHostPssKb` | {'int': 1314} |
| `sessionSyncPssKb` | {'int': 1314} |
| `storeFusePssKb` | {'int': 1314} |
| `supervisorPssKb` | {'int': 1314} |
| `systemdJournaldPssKb` | {'int': 1314} |
| `systemdOtherPssKb` | {'int': 1314} |
| `trustAnchorsPssKb` | {'int': 1314} |
| `uaGovernorPssKb` | {'int': 1314} |
| `unrecognizedNodeProcesses` | {'int': 1314} |
| `unrecognizedNodePssKb` | {'int': 1314} |
| `unrecognizedOtherPssKb` | {'int': 1314} |
| `webBotAuthPssKb` | {'int': 1314} |
| `websockifyPssKb` | {'int': 1314} |
| `windowRouterPssKb` | {'int': 1314} |
| `x11vncPssKb` | {'int': 1314} |
| `xfcePanelPssKb` | {'int': 1314} |
| `xfwm4PssKb` | {'int': 1314} |
| `xvfbPssKb` | {'int': 1314} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 257} |
| `kind` | {'str': 257} |
| `source` | {'str': 257} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1314 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
