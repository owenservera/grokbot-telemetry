# sandbox_telemetry_parse — 2026-12-29 21:59:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2127143 lines=3022
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1373 |
| `process_role_sample` | 1373 |
| `store_fuse_start` | 268 |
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
| `chromeBrowserPssKb` | {'int': 1373} |
| `chromeGpuPssKb` | {'int': 1373} |
| `chromeOtherPssKb` | {'int': 1373} |
| `chromeProcesses` | {'int': 1373} |
| `chromeProfiles` | {'int': 1373} |
| `chromeRendererMaxPssKb` | {'int': 1373} |
| `chromeRendererPssKb` | {'int': 1373} |
| `chromeRenderers` | {'int': 1373} |
| `chromeTabs` | {'int': 1373} |
| `chromeTabsProbedProfiles` | {'int': 1373} |
| `chromeUtilityPssKb` | {'int': 1373} |
| `desktopPssKb` | {'int': 1373} |
| `hostPssKb` | {'int': 1373} |
| `initMode` | {'str': 1373} |
| `kind` | {'str': 1373} |
| `memAvailableKb` | {'int': 1373} |
| `memTotalKb` | {'int': 1373} |
| `memoryTuning` | {'bool': 1373} |
| `otherPssKb` | {'int': 1373} |
| `processes` | {'int': 1373} |
| `pssFallbackProcesses` | {'int': 1373} |
| `pssShmemKb` | {'int': 1373} |
| `shmemKb` | {'int': 1373} |
| `systemdProcesses` | {'int': 1373} |
| `systemdPssKb` | {'int': 1373} |
| `tmpfsDevShmKb` | {'int': 1373} |
| `tmpfsOtherKb` | {'int': 1373} |
| `tmpfsRunKb` | {'int': 1373} |
| `tmpfsRunUserKb` | {'int': 1373} |
| `tmpfsTailnetKb` | {'int': 1373} |
| `tmpfsTotalUsedKb` | {'int': 1373} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1373} |
| `boundedLogPssKb` | {'int': 1373} |
| `boxNodeOtherPssKb` | {'int': 1373} |
| `boxSystemPssKb` | {'int': 1373} |
| `cookiePersistPssKb` | {'int': 1373} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1373} |
| `desktopOtherPssKb` | {'int': 1373} |
| `egressTunnelPssKb` | {'int': 1373} |
| `execDaemonPrimaryPssKb` | {'int': 1373} |
| `execDaemonWindowProcesses` | {'int': 1373} |
| `execDaemonWindowPssKb` | {'int': 1373} |
| `exitWatchPssKb` | {'int': 1373} |
| `kind` | {'str': 1373} |
| `memoryTuning` | {'bool': 1373} |
| `memoryWatchPssKb` | {'int': 1373} |
| `picomPssKb` | {'int': 1373} |
| `playwrightServerPssKb` | {'int': 1373} |
| `playwrightWorkerPssKb` | {'int': 1373} |
| `sandHostPssKb` | {'int': 1373} |
| `sessionSyncPssKb` | {'int': 1373} |
| `storeFusePssKb` | {'int': 1373} |
| `supervisorPssKb` | {'int': 1373} |
| `systemdJournaldPssKb` | {'int': 1373} |
| `systemdOtherPssKb` | {'int': 1373} |
| `trustAnchorsPssKb` | {'int': 1373} |
| `uaGovernorPssKb` | {'int': 1373} |
| `unrecognizedNodeProcesses` | {'int': 1373} |
| `unrecognizedNodePssKb` | {'int': 1373} |
| `unrecognizedOtherPssKb` | {'int': 1373} |
| `webBotAuthPssKb` | {'int': 1373} |
| `websockifyPssKb` | {'int': 1373} |
| `windowRouterPssKb` | {'int': 1373} |
| `x11vncPssKb` | {'int': 1373} |
| `xfcePanelPssKb` | {'int': 1373} |
| `xfwm4PssKb` | {'int': 1373} |
| `xvfbPssKb` | {'int': 1373} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 268} |
| `kind` | {'str': 268} |
| `source` | {'str': 268} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1373 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
