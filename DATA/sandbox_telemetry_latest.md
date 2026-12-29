# sandbox_telemetry_parse — 2026-12-29 21:04:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2062339 lines=2933
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1331 |
| `process_role_sample` | 1331 |
| `store_fuse_start` | 263 |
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
| `chromeBrowserPssKb` | {'int': 1331} |
| `chromeGpuPssKb` | {'int': 1331} |
| `chromeOtherPssKb` | {'int': 1331} |
| `chromeProcesses` | {'int': 1331} |
| `chromeProfiles` | {'int': 1331} |
| `chromeRendererMaxPssKb` | {'int': 1331} |
| `chromeRendererPssKb` | {'int': 1331} |
| `chromeRenderers` | {'int': 1331} |
| `chromeTabs` | {'int': 1331} |
| `chromeTabsProbedProfiles` | {'int': 1331} |
| `chromeUtilityPssKb` | {'int': 1331} |
| `desktopPssKb` | {'int': 1331} |
| `hostPssKb` | {'int': 1331} |
| `initMode` | {'str': 1331} |
| `kind` | {'str': 1331} |
| `memAvailableKb` | {'int': 1331} |
| `memTotalKb` | {'int': 1331} |
| `memoryTuning` | {'bool': 1331} |
| `otherPssKb` | {'int': 1331} |
| `processes` | {'int': 1331} |
| `pssFallbackProcesses` | {'int': 1331} |
| `pssShmemKb` | {'int': 1331} |
| `shmemKb` | {'int': 1331} |
| `systemdProcesses` | {'int': 1331} |
| `systemdPssKb` | {'int': 1331} |
| `tmpfsDevShmKb` | {'int': 1331} |
| `tmpfsOtherKb` | {'int': 1331} |
| `tmpfsRunKb` | {'int': 1331} |
| `tmpfsRunUserKb` | {'int': 1331} |
| `tmpfsTailnetKb` | {'int': 1331} |
| `tmpfsTotalUsedKb` | {'int': 1331} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1331} |
| `boundedLogPssKb` | {'int': 1331} |
| `boxNodeOtherPssKb` | {'int': 1331} |
| `boxSystemPssKb` | {'int': 1331} |
| `cookiePersistPssKb` | {'int': 1331} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1331} |
| `desktopOtherPssKb` | {'int': 1331} |
| `egressTunnelPssKb` | {'int': 1331} |
| `execDaemonPrimaryPssKb` | {'int': 1331} |
| `execDaemonWindowProcesses` | {'int': 1331} |
| `execDaemonWindowPssKb` | {'int': 1331} |
| `exitWatchPssKb` | {'int': 1331} |
| `kind` | {'str': 1331} |
| `memoryTuning` | {'bool': 1331} |
| `memoryWatchPssKb` | {'int': 1331} |
| `picomPssKb` | {'int': 1331} |
| `playwrightServerPssKb` | {'int': 1331} |
| `playwrightWorkerPssKb` | {'int': 1331} |
| `sandHostPssKb` | {'int': 1331} |
| `sessionSyncPssKb` | {'int': 1331} |
| `storeFusePssKb` | {'int': 1331} |
| `supervisorPssKb` | {'int': 1331} |
| `systemdJournaldPssKb` | {'int': 1331} |
| `systemdOtherPssKb` | {'int': 1331} |
| `trustAnchorsPssKb` | {'int': 1331} |
| `uaGovernorPssKb` | {'int': 1331} |
| `unrecognizedNodeProcesses` | {'int': 1331} |
| `unrecognizedNodePssKb` | {'int': 1331} |
| `unrecognizedOtherPssKb` | {'int': 1331} |
| `webBotAuthPssKb` | {'int': 1331} |
| `websockifyPssKb` | {'int': 1331} |
| `windowRouterPssKb` | {'int': 1331} |
| `x11vncPssKb` | {'int': 1331} |
| `xfcePanelPssKb` | {'int': 1331} |
| `xfwm4PssKb` | {'int': 1331} |
| `xvfbPssKb` | {'int': 1331} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 263} |
| `kind` | {'str': 263} |
| `source` | {'str': 263} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1331 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
