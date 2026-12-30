# sandbox_telemetry_parse — 2026-12-30 21:44:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3695235 lines=5252
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2385 |
| `process_role_sample` | 2385 |
| `store_fuse_start` | 472 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2385} |
| `chromeGpuPssKb` | {'int': 2385} |
| `chromeOtherPssKb` | {'int': 2385} |
| `chromeProcesses` | {'int': 2385} |
| `chromeProfiles` | {'int': 2385} |
| `chromeRendererMaxPssKb` | {'int': 2385} |
| `chromeRendererPssKb` | {'int': 2385} |
| `chromeRenderers` | {'int': 2385} |
| `chromeTabs` | {'int': 2385} |
| `chromeTabsProbedProfiles` | {'int': 2385} |
| `chromeUtilityPssKb` | {'int': 2385} |
| `desktopPssKb` | {'int': 2385} |
| `hostPssKb` | {'int': 2385} |
| `initMode` | {'str': 2385} |
| `kind` | {'str': 2385} |
| `memAvailableKb` | {'int': 2385} |
| `memTotalKb` | {'int': 2385} |
| `memoryTuning` | {'bool': 2385} |
| `otherPssKb` | {'int': 2385} |
| `processes` | {'int': 2385} |
| `pssFallbackProcesses` | {'int': 2385} |
| `pssShmemKb` | {'int': 2385} |
| `shmemKb` | {'int': 2385} |
| `systemdProcesses` | {'int': 2385} |
| `systemdPssKb` | {'int': 2385} |
| `tmpfsDevShmKb` | {'int': 2385} |
| `tmpfsOtherKb` | {'int': 2385} |
| `tmpfsRunKb` | {'int': 2385} |
| `tmpfsRunUserKb` | {'int': 2385} |
| `tmpfsTailnetKb` | {'int': 2385} |
| `tmpfsTotalUsedKb` | {'int': 2385} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2385} |
| `boundedLogPssKb` | {'int': 2385} |
| `boxNodeOtherPssKb` | {'int': 2385} |
| `boxSystemPssKb` | {'int': 2385} |
| `cookiePersistPssKb` | {'int': 2385} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2385} |
| `desktopOtherPssKb` | {'int': 2385} |
| `egressTunnelPssKb` | {'int': 2385} |
| `execDaemonPrimaryPssKb` | {'int': 2385} |
| `execDaemonWindowProcesses` | {'int': 2385} |
| `execDaemonWindowPssKb` | {'int': 2385} |
| `exitWatchPssKb` | {'int': 2385} |
| `kind` | {'str': 2385} |
| `memoryTuning` | {'bool': 2385} |
| `memoryWatchPssKb` | {'int': 2385} |
| `picomPssKb` | {'int': 2385} |
| `playwrightServerPssKb` | {'int': 2385} |
| `playwrightWorkerPssKb` | {'int': 2385} |
| `sandHostPssKb` | {'int': 2385} |
| `sessionSyncPssKb` | {'int': 2385} |
| `storeFusePssKb` | {'int': 2385} |
| `supervisorPssKb` | {'int': 2385} |
| `systemdJournaldPssKb` | {'int': 2385} |
| `systemdOtherPssKb` | {'int': 2385} |
| `trustAnchorsPssKb` | {'int': 2385} |
| `uaGovernorPssKb` | {'int': 2385} |
| `unrecognizedNodeProcesses` | {'int': 2385} |
| `unrecognizedNodePssKb` | {'int': 2385} |
| `unrecognizedOtherPssKb` | {'int': 2385} |
| `webBotAuthPssKb` | {'int': 2385} |
| `websockifyPssKb` | {'int': 2385} |
| `windowRouterPssKb` | {'int': 2385} |
| `x11vncPssKb` | {'int': 2385} |
| `xfcePanelPssKb` | {'int': 2385} |
| `xfwm4PssKb` | {'int': 2385} |
| `xvfbPssKb` | {'int': 2385} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2385 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
