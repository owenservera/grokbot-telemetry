# sandbox_telemetry_parse — 2026-12-29 22:05:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2134956 lines=3034
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1378 |
| `process_role_sample` | 1378 |
| `store_fuse_start` | 270 |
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
| `chromeBrowserPssKb` | {'int': 1378} |
| `chromeGpuPssKb` | {'int': 1378} |
| `chromeOtherPssKb` | {'int': 1378} |
| `chromeProcesses` | {'int': 1378} |
| `chromeProfiles` | {'int': 1378} |
| `chromeRendererMaxPssKb` | {'int': 1378} |
| `chromeRendererPssKb` | {'int': 1378} |
| `chromeRenderers` | {'int': 1378} |
| `chromeTabs` | {'int': 1378} |
| `chromeTabsProbedProfiles` | {'int': 1378} |
| `chromeUtilityPssKb` | {'int': 1378} |
| `desktopPssKb` | {'int': 1378} |
| `hostPssKb` | {'int': 1378} |
| `initMode` | {'str': 1378} |
| `kind` | {'str': 1378} |
| `memAvailableKb` | {'int': 1378} |
| `memTotalKb` | {'int': 1378} |
| `memoryTuning` | {'bool': 1378} |
| `otherPssKb` | {'int': 1378} |
| `processes` | {'int': 1378} |
| `pssFallbackProcesses` | {'int': 1378} |
| `pssShmemKb` | {'int': 1378} |
| `shmemKb` | {'int': 1378} |
| `systemdProcesses` | {'int': 1378} |
| `systemdPssKb` | {'int': 1378} |
| `tmpfsDevShmKb` | {'int': 1378} |
| `tmpfsOtherKb` | {'int': 1378} |
| `tmpfsRunKb` | {'int': 1378} |
| `tmpfsRunUserKb` | {'int': 1378} |
| `tmpfsTailnetKb` | {'int': 1378} |
| `tmpfsTotalUsedKb` | {'int': 1378} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1378} |
| `boundedLogPssKb` | {'int': 1378} |
| `boxNodeOtherPssKb` | {'int': 1378} |
| `boxSystemPssKb` | {'int': 1378} |
| `cookiePersistPssKb` | {'int': 1378} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1378} |
| `desktopOtherPssKb` | {'int': 1378} |
| `egressTunnelPssKb` | {'int': 1378} |
| `execDaemonPrimaryPssKb` | {'int': 1378} |
| `execDaemonWindowProcesses` | {'int': 1378} |
| `execDaemonWindowPssKb` | {'int': 1378} |
| `exitWatchPssKb` | {'int': 1378} |
| `kind` | {'str': 1378} |
| `memoryTuning` | {'bool': 1378} |
| `memoryWatchPssKb` | {'int': 1378} |
| `picomPssKb` | {'int': 1378} |
| `playwrightServerPssKb` | {'int': 1378} |
| `playwrightWorkerPssKb` | {'int': 1378} |
| `sandHostPssKb` | {'int': 1378} |
| `sessionSyncPssKb` | {'int': 1378} |
| `storeFusePssKb` | {'int': 1378} |
| `supervisorPssKb` | {'int': 1378} |
| `systemdJournaldPssKb` | {'int': 1378} |
| `systemdOtherPssKb` | {'int': 1378} |
| `trustAnchorsPssKb` | {'int': 1378} |
| `uaGovernorPssKb` | {'int': 1378} |
| `unrecognizedNodeProcesses` | {'int': 1378} |
| `unrecognizedNodePssKb` | {'int': 1378} |
| `unrecognizedOtherPssKb` | {'int': 1378} |
| `webBotAuthPssKb` | {'int': 1378} |
| `websockifyPssKb` | {'int': 1378} |
| `windowRouterPssKb` | {'int': 1378} |
| `x11vncPssKb` | {'int': 1378} |
| `xfcePanelPssKb` | {'int': 1378} |
| `xfwm4PssKb` | {'int': 1378} |
| `xvfbPssKb` | {'int': 1378} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 270} |
| `kind` | {'str': 270} |
| `source` | {'str': 270} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1378 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
