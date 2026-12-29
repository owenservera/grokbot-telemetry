# sandbox_telemetry_parse — 2026-12-29 22:20:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2147377 lines=3052
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1386 |
| `process_role_sample` | 1386 |
| `store_fuse_start` | 272 |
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
| `chromeBrowserPssKb` | {'int': 1386} |
| `chromeGpuPssKb` | {'int': 1386} |
| `chromeOtherPssKb` | {'int': 1386} |
| `chromeProcesses` | {'int': 1386} |
| `chromeProfiles` | {'int': 1386} |
| `chromeRendererMaxPssKb` | {'int': 1386} |
| `chromeRendererPssKb` | {'int': 1386} |
| `chromeRenderers` | {'int': 1386} |
| `chromeTabs` | {'int': 1386} |
| `chromeTabsProbedProfiles` | {'int': 1386} |
| `chromeUtilityPssKb` | {'int': 1386} |
| `desktopPssKb` | {'int': 1386} |
| `hostPssKb` | {'int': 1386} |
| `initMode` | {'str': 1386} |
| `kind` | {'str': 1386} |
| `memAvailableKb` | {'int': 1386} |
| `memTotalKb` | {'int': 1386} |
| `memoryTuning` | {'bool': 1386} |
| `otherPssKb` | {'int': 1386} |
| `processes` | {'int': 1386} |
| `pssFallbackProcesses` | {'int': 1386} |
| `pssShmemKb` | {'int': 1386} |
| `shmemKb` | {'int': 1386} |
| `systemdProcesses` | {'int': 1386} |
| `systemdPssKb` | {'int': 1386} |
| `tmpfsDevShmKb` | {'int': 1386} |
| `tmpfsOtherKb` | {'int': 1386} |
| `tmpfsRunKb` | {'int': 1386} |
| `tmpfsRunUserKb` | {'int': 1386} |
| `tmpfsTailnetKb` | {'int': 1386} |
| `tmpfsTotalUsedKb` | {'int': 1386} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1386} |
| `boundedLogPssKb` | {'int': 1386} |
| `boxNodeOtherPssKb` | {'int': 1386} |
| `boxSystemPssKb` | {'int': 1386} |
| `cookiePersistPssKb` | {'int': 1386} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1386} |
| `desktopOtherPssKb` | {'int': 1386} |
| `egressTunnelPssKb` | {'int': 1386} |
| `execDaemonPrimaryPssKb` | {'int': 1386} |
| `execDaemonWindowProcesses` | {'int': 1386} |
| `execDaemonWindowPssKb` | {'int': 1386} |
| `exitWatchPssKb` | {'int': 1386} |
| `kind` | {'str': 1386} |
| `memoryTuning` | {'bool': 1386} |
| `memoryWatchPssKb` | {'int': 1386} |
| `picomPssKb` | {'int': 1386} |
| `playwrightServerPssKb` | {'int': 1386} |
| `playwrightWorkerPssKb` | {'int': 1386} |
| `sandHostPssKb` | {'int': 1386} |
| `sessionSyncPssKb` | {'int': 1386} |
| `storeFusePssKb` | {'int': 1386} |
| `supervisorPssKb` | {'int': 1386} |
| `systemdJournaldPssKb` | {'int': 1386} |
| `systemdOtherPssKb` | {'int': 1386} |
| `trustAnchorsPssKb` | {'int': 1386} |
| `uaGovernorPssKb` | {'int': 1386} |
| `unrecognizedNodeProcesses` | {'int': 1386} |
| `unrecognizedNodePssKb` | {'int': 1386} |
| `unrecognizedOtherPssKb` | {'int': 1386} |
| `webBotAuthPssKb` | {'int': 1386} |
| `websockifyPssKb` | {'int': 1386} |
| `windowRouterPssKb` | {'int': 1386} |
| `x11vncPssKb` | {'int': 1386} |
| `xfcePanelPssKb` | {'int': 1386} |
| `xfwm4PssKb` | {'int': 1386} |
| `xvfbPssKb` | {'int': 1386} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 272} |
| `kind` | {'str': 272} |
| `source` | {'str': 272} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1386 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
