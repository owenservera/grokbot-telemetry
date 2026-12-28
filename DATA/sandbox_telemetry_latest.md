# sandbox_telemetry_parse — 2026-12-28 16:02:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=118229 lines=172
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 76 |
| `process_role_sample` | 76 |
| `store_fuse_start` | 12 |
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
| `chromeBrowserPssKb` | {'int': 76} |
| `chromeGpuPssKb` | {'int': 76} |
| `chromeOtherPssKb` | {'int': 76} |
| `chromeProcesses` | {'int': 76} |
| `chromeProfiles` | {'int': 76} |
| `chromeRendererMaxPssKb` | {'int': 76} |
| `chromeRendererPssKb` | {'int': 76} |
| `chromeRenderers` | {'int': 76} |
| `chromeTabs` | {'int': 76} |
| `chromeTabsProbedProfiles` | {'int': 76} |
| `chromeUtilityPssKb` | {'int': 76} |
| `desktopPssKb` | {'int': 76} |
| `hostPssKb` | {'int': 76} |
| `initMode` | {'str': 76} |
| `kind` | {'str': 76} |
| `memAvailableKb` | {'int': 76} |
| `memTotalKb` | {'int': 76} |
| `memoryTuning` | {'bool': 76} |
| `otherPssKb` | {'int': 76} |
| `processes` | {'int': 76} |
| `pssFallbackProcesses` | {'int': 76} |
| `pssShmemKb` | {'int': 76} |
| `shmemKb` | {'int': 76} |
| `systemdProcesses` | {'int': 76} |
| `systemdPssKb` | {'int': 76} |
| `tmpfsDevShmKb` | {'int': 76} |
| `tmpfsOtherKb` | {'int': 76} |
| `tmpfsRunKb` | {'int': 76} |
| `tmpfsRunUserKb` | {'int': 76} |
| `tmpfsTailnetKb` | {'int': 76} |
| `tmpfsTotalUsedKb` | {'int': 76} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 76} |
| `boundedLogPssKb` | {'int': 76} |
| `boxNodeOtherPssKb` | {'int': 76} |
| `boxSystemPssKb` | {'int': 76} |
| `cookiePersistPssKb` | {'int': 76} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 76} |
| `desktopOtherPssKb` | {'int': 76} |
| `egressTunnelPssKb` | {'int': 76} |
| `execDaemonPrimaryPssKb` | {'int': 76} |
| `execDaemonWindowProcesses` | {'int': 76} |
| `execDaemonWindowPssKb` | {'int': 76} |
| `exitWatchPssKb` | {'int': 76} |
| `kind` | {'str': 76} |
| `memoryTuning` | {'bool': 76} |
| `memoryWatchPssKb` | {'int': 76} |
| `picomPssKb` | {'int': 76} |
| `playwrightServerPssKb` | {'int': 76} |
| `playwrightWorkerPssKb` | {'int': 76} |
| `sandHostPssKb` | {'int': 76} |
| `sessionSyncPssKb` | {'int': 76} |
| `storeFusePssKb` | {'int': 76} |
| `supervisorPssKb` | {'int': 76} |
| `systemdJournaldPssKb` | {'int': 76} |
| `systemdOtherPssKb` | {'int': 76} |
| `trustAnchorsPssKb` | {'int': 76} |
| `uaGovernorPssKb` | {'int': 76} |
| `unrecognizedNodeProcesses` | {'int': 76} |
| `unrecognizedNodePssKb` | {'int': 76} |
| `unrecognizedOtherPssKb` | {'int': 76} |
| `webBotAuthPssKb` | {'int': 76} |
| `websockifyPssKb` | {'int': 76} |
| `windowRouterPssKb` | {'int': 76} |
| `x11vncPssKb` | {'int': 76} |
| `xfcePanelPssKb` | {'int': 76} |
| `xfwm4PssKb` | {'int': 76} |
| `xvfbPssKb` | {'int': 76} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 12} |
| `kind` | {'str': 12} |
| `source` | {'str': 12} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=76 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
