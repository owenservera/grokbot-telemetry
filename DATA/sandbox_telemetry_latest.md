# sandbox_telemetry_parse — 2026-12-31 22:11:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5260828 lines=7505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3394 |
| `process_role_sample` | 3394 |
| `store_fuse_start` | 705 |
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
| `chromeBrowserPssKb` | {'int': 3394} |
| `chromeGpuPssKb` | {'int': 3394} |
| `chromeOtherPssKb` | {'int': 3394} |
| `chromeProcesses` | {'int': 3394} |
| `chromeProfiles` | {'int': 3394} |
| `chromeRendererMaxPssKb` | {'int': 3394} |
| `chromeRendererPssKb` | {'int': 3394} |
| `chromeRenderers` | {'int': 3394} |
| `chromeTabs` | {'int': 3394} |
| `chromeTabsProbedProfiles` | {'int': 3394} |
| `chromeUtilityPssKb` | {'int': 3394} |
| `desktopPssKb` | {'int': 3394} |
| `hostPssKb` | {'int': 3394} |
| `initMode` | {'str': 3394} |
| `kind` | {'str': 3394} |
| `memAvailableKb` | {'int': 3394} |
| `memTotalKb` | {'int': 3394} |
| `memoryTuning` | {'bool': 3394} |
| `otherPssKb` | {'int': 3394} |
| `processes` | {'int': 3394} |
| `pssFallbackProcesses` | {'int': 3394} |
| `pssShmemKb` | {'int': 3394} |
| `shmemKb` | {'int': 3394} |
| `systemdProcesses` | {'int': 3394} |
| `systemdPssKb` | {'int': 3394} |
| `tmpfsDevShmKb` | {'int': 3394} |
| `tmpfsOtherKb` | {'int': 3394} |
| `tmpfsRunKb` | {'int': 3394} |
| `tmpfsRunUserKb` | {'int': 3394} |
| `tmpfsTailnetKb` | {'int': 3394} |
| `tmpfsTotalUsedKb` | {'int': 3394} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3394} |
| `boundedLogPssKb` | {'int': 3394} |
| `boxNodeOtherPssKb` | {'int': 3394} |
| `boxSystemPssKb` | {'int': 3394} |
| `cookiePersistPssKb` | {'int': 3394} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3394} |
| `desktopOtherPssKb` | {'int': 3394} |
| `egressTunnelPssKb` | {'int': 3394} |
| `execDaemonPrimaryPssKb` | {'int': 3394} |
| `execDaemonWindowProcesses` | {'int': 3394} |
| `execDaemonWindowPssKb` | {'int': 3394} |
| `exitWatchPssKb` | {'int': 3394} |
| `kind` | {'str': 3394} |
| `memoryTuning` | {'bool': 3394} |
| `memoryWatchPssKb` | {'int': 3394} |
| `picomPssKb` | {'int': 3394} |
| `playwrightServerPssKb` | {'int': 3394} |
| `playwrightWorkerPssKb` | {'int': 3394} |
| `sandHostPssKb` | {'int': 3394} |
| `sessionSyncPssKb` | {'int': 3394} |
| `storeFusePssKb` | {'int': 3394} |
| `supervisorPssKb` | {'int': 3394} |
| `systemdJournaldPssKb` | {'int': 3394} |
| `systemdOtherPssKb` | {'int': 3394} |
| `trustAnchorsPssKb` | {'int': 3394} |
| `uaGovernorPssKb` | {'int': 3394} |
| `unrecognizedNodeProcesses` | {'int': 3394} |
| `unrecognizedNodePssKb` | {'int': 3394} |
| `unrecognizedOtherPssKb` | {'int': 3394} |
| `webBotAuthPssKb` | {'int': 3394} |
| `websockifyPssKb` | {'int': 3394} |
| `windowRouterPssKb` | {'int': 3394} |
| `x11vncPssKb` | {'int': 3394} |
| `xfcePanelPssKb` | {'int': 3394} |
| `xfwm4PssKb` | {'int': 3394} |
| `xvfbPssKb` | {'int': 3394} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 705} |
| `kind` | {'str': 705} |
| `source` | {'str': 705} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3394 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
