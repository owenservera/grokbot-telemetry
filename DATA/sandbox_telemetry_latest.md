# sandbox_telemetry_parse — 2026-12-28 20:19:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=405142 lines=585
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 261 |
| `process_role_sample` | 261 |
| `store_fuse_start` | 55 |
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
| `chromeBrowserPssKb` | {'int': 261} |
| `chromeGpuPssKb` | {'int': 261} |
| `chromeOtherPssKb` | {'int': 261} |
| `chromeProcesses` | {'int': 261} |
| `chromeProfiles` | {'int': 261} |
| `chromeRendererMaxPssKb` | {'int': 261} |
| `chromeRendererPssKb` | {'int': 261} |
| `chromeRenderers` | {'int': 261} |
| `chromeTabs` | {'int': 261} |
| `chromeTabsProbedProfiles` | {'int': 261} |
| `chromeUtilityPssKb` | {'int': 261} |
| `desktopPssKb` | {'int': 261} |
| `hostPssKb` | {'int': 261} |
| `initMode` | {'str': 261} |
| `kind` | {'str': 261} |
| `memAvailableKb` | {'int': 261} |
| `memTotalKb` | {'int': 261} |
| `memoryTuning` | {'bool': 261} |
| `otherPssKb` | {'int': 261} |
| `processes` | {'int': 261} |
| `pssFallbackProcesses` | {'int': 261} |
| `pssShmemKb` | {'int': 261} |
| `shmemKb` | {'int': 261} |
| `systemdProcesses` | {'int': 261} |
| `systemdPssKb` | {'int': 261} |
| `tmpfsDevShmKb` | {'int': 261} |
| `tmpfsOtherKb` | {'int': 261} |
| `tmpfsRunKb` | {'int': 261} |
| `tmpfsRunUserKb` | {'int': 261} |
| `tmpfsTailnetKb` | {'int': 261} |
| `tmpfsTotalUsedKb` | {'int': 261} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 261} |
| `boundedLogPssKb` | {'int': 261} |
| `boxNodeOtherPssKb` | {'int': 261} |
| `boxSystemPssKb` | {'int': 261} |
| `cookiePersistPssKb` | {'int': 261} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 261} |
| `desktopOtherPssKb` | {'int': 261} |
| `egressTunnelPssKb` | {'int': 261} |
| `execDaemonPrimaryPssKb` | {'int': 261} |
| `execDaemonWindowProcesses` | {'int': 261} |
| `execDaemonWindowPssKb` | {'int': 261} |
| `exitWatchPssKb` | {'int': 261} |
| `kind` | {'str': 261} |
| `memoryTuning` | {'bool': 261} |
| `memoryWatchPssKb` | {'int': 261} |
| `picomPssKb` | {'int': 261} |
| `playwrightServerPssKb` | {'int': 261} |
| `playwrightWorkerPssKb` | {'int': 261} |
| `sandHostPssKb` | {'int': 261} |
| `sessionSyncPssKb` | {'int': 261} |
| `storeFusePssKb` | {'int': 261} |
| `supervisorPssKb` | {'int': 261} |
| `systemdJournaldPssKb` | {'int': 261} |
| `systemdOtherPssKb` | {'int': 261} |
| `trustAnchorsPssKb` | {'int': 261} |
| `uaGovernorPssKb` | {'int': 261} |
| `unrecognizedNodeProcesses` | {'int': 261} |
| `unrecognizedNodePssKb` | {'int': 261} |
| `unrecognizedOtherPssKb` | {'int': 261} |
| `webBotAuthPssKb` | {'int': 261} |
| `websockifyPssKb` | {'int': 261} |
| `windowRouterPssKb` | {'int': 261} |
| `x11vncPssKb` | {'int': 261} |
| `xfcePanelPssKb` | {'int': 261} |
| `xfwm4PssKb` | {'int': 261} |
| `xvfbPssKb` | {'int': 261} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 55} |
| `kind` | {'str': 55} |
| `source` | {'str': 55} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=261 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
