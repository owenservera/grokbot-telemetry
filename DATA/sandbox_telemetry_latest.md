# sandbox_telemetry_parse — 2026-12-30 18:55:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3502911 lines=4977
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2261 |
| `process_role_sample` | 2261 |
| `store_fuse_start` | 447 |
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
| `chromeBrowserPssKb` | {'int': 2261} |
| `chromeGpuPssKb` | {'int': 2261} |
| `chromeOtherPssKb` | {'int': 2261} |
| `chromeProcesses` | {'int': 2261} |
| `chromeProfiles` | {'int': 2261} |
| `chromeRendererMaxPssKb` | {'int': 2261} |
| `chromeRendererPssKb` | {'int': 2261} |
| `chromeRenderers` | {'int': 2261} |
| `chromeTabs` | {'int': 2261} |
| `chromeTabsProbedProfiles` | {'int': 2261} |
| `chromeUtilityPssKb` | {'int': 2261} |
| `desktopPssKb` | {'int': 2261} |
| `hostPssKb` | {'int': 2261} |
| `initMode` | {'str': 2261} |
| `kind` | {'str': 2261} |
| `memAvailableKb` | {'int': 2261} |
| `memTotalKb` | {'int': 2261} |
| `memoryTuning` | {'bool': 2261} |
| `otherPssKb` | {'int': 2261} |
| `processes` | {'int': 2261} |
| `pssFallbackProcesses` | {'int': 2261} |
| `pssShmemKb` | {'int': 2261} |
| `shmemKb` | {'int': 2261} |
| `systemdProcesses` | {'int': 2261} |
| `systemdPssKb` | {'int': 2261} |
| `tmpfsDevShmKb` | {'int': 2261} |
| `tmpfsOtherKb` | {'int': 2261} |
| `tmpfsRunKb` | {'int': 2261} |
| `tmpfsRunUserKb` | {'int': 2261} |
| `tmpfsTailnetKb` | {'int': 2261} |
| `tmpfsTotalUsedKb` | {'int': 2261} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2261} |
| `boundedLogPssKb` | {'int': 2261} |
| `boxNodeOtherPssKb` | {'int': 2261} |
| `boxSystemPssKb` | {'int': 2261} |
| `cookiePersistPssKb` | {'int': 2261} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2261} |
| `desktopOtherPssKb` | {'int': 2261} |
| `egressTunnelPssKb` | {'int': 2261} |
| `execDaemonPrimaryPssKb` | {'int': 2261} |
| `execDaemonWindowProcesses` | {'int': 2261} |
| `execDaemonWindowPssKb` | {'int': 2261} |
| `exitWatchPssKb` | {'int': 2261} |
| `kind` | {'str': 2261} |
| `memoryTuning` | {'bool': 2261} |
| `memoryWatchPssKb` | {'int': 2261} |
| `picomPssKb` | {'int': 2261} |
| `playwrightServerPssKb` | {'int': 2261} |
| `playwrightWorkerPssKb` | {'int': 2261} |
| `sandHostPssKb` | {'int': 2261} |
| `sessionSyncPssKb` | {'int': 2261} |
| `storeFusePssKb` | {'int': 2261} |
| `supervisorPssKb` | {'int': 2261} |
| `systemdJournaldPssKb` | {'int': 2261} |
| `systemdOtherPssKb` | {'int': 2261} |
| `trustAnchorsPssKb` | {'int': 2261} |
| `uaGovernorPssKb` | {'int': 2261} |
| `unrecognizedNodeProcesses` | {'int': 2261} |
| `unrecognizedNodePssKb` | {'int': 2261} |
| `unrecognizedOtherPssKb` | {'int': 2261} |
| `webBotAuthPssKb` | {'int': 2261} |
| `websockifyPssKb` | {'int': 2261} |
| `windowRouterPssKb` | {'int': 2261} |
| `x11vncPssKb` | {'int': 2261} |
| `xfcePanelPssKb` | {'int': 2261} |
| `xfwm4PssKb` | {'int': 2261} |
| `xvfbPssKb` | {'int': 2261} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 447} |
| `kind` | {'str': 447} |
| `source` | {'str': 447} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2261 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
