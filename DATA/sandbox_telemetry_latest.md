# sandbox_telemetry_parse — 2026-12-28 23:07:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=598814 lines=860
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 386 |
| `process_role_sample` | 386 |
| `store_fuse_start` | 80 |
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
| `chromeBrowserPssKb` | {'int': 386} |
| `chromeGpuPssKb` | {'int': 386} |
| `chromeOtherPssKb` | {'int': 386} |
| `chromeProcesses` | {'int': 386} |
| `chromeProfiles` | {'int': 386} |
| `chromeRendererMaxPssKb` | {'int': 386} |
| `chromeRendererPssKb` | {'int': 386} |
| `chromeRenderers` | {'int': 386} |
| `chromeTabs` | {'int': 386} |
| `chromeTabsProbedProfiles` | {'int': 386} |
| `chromeUtilityPssKb` | {'int': 386} |
| `desktopPssKb` | {'int': 386} |
| `hostPssKb` | {'int': 386} |
| `initMode` | {'str': 386} |
| `kind` | {'str': 386} |
| `memAvailableKb` | {'int': 386} |
| `memTotalKb` | {'int': 386} |
| `memoryTuning` | {'bool': 386} |
| `otherPssKb` | {'int': 386} |
| `processes` | {'int': 386} |
| `pssFallbackProcesses` | {'int': 386} |
| `pssShmemKb` | {'int': 386} |
| `shmemKb` | {'int': 386} |
| `systemdProcesses` | {'int': 386} |
| `systemdPssKb` | {'int': 386} |
| `tmpfsDevShmKb` | {'int': 386} |
| `tmpfsOtherKb` | {'int': 386} |
| `tmpfsRunKb` | {'int': 386} |
| `tmpfsRunUserKb` | {'int': 386} |
| `tmpfsTailnetKb` | {'int': 386} |
| `tmpfsTotalUsedKb` | {'int': 386} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 386} |
| `boundedLogPssKb` | {'int': 386} |
| `boxNodeOtherPssKb` | {'int': 386} |
| `boxSystemPssKb` | {'int': 386} |
| `cookiePersistPssKb` | {'int': 386} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 386} |
| `desktopOtherPssKb` | {'int': 386} |
| `egressTunnelPssKb` | {'int': 386} |
| `execDaemonPrimaryPssKb` | {'int': 386} |
| `execDaemonWindowProcesses` | {'int': 386} |
| `execDaemonWindowPssKb` | {'int': 386} |
| `exitWatchPssKb` | {'int': 386} |
| `kind` | {'str': 386} |
| `memoryTuning` | {'bool': 386} |
| `memoryWatchPssKb` | {'int': 386} |
| `picomPssKb` | {'int': 386} |
| `playwrightServerPssKb` | {'int': 386} |
| `playwrightWorkerPssKb` | {'int': 386} |
| `sandHostPssKb` | {'int': 386} |
| `sessionSyncPssKb` | {'int': 386} |
| `storeFusePssKb` | {'int': 386} |
| `supervisorPssKb` | {'int': 386} |
| `systemdJournaldPssKb` | {'int': 386} |
| `systemdOtherPssKb` | {'int': 386} |
| `trustAnchorsPssKb` | {'int': 386} |
| `uaGovernorPssKb` | {'int': 386} |
| `unrecognizedNodeProcesses` | {'int': 386} |
| `unrecognizedNodePssKb` | {'int': 386} |
| `unrecognizedOtherPssKb` | {'int': 386} |
| `webBotAuthPssKb` | {'int': 386} |
| `websockifyPssKb` | {'int': 386} |
| `windowRouterPssKb` | {'int': 386} |
| `x11vncPssKb` | {'int': 386} |
| `xfcePanelPssKb` | {'int': 386} |
| `xfwm4PssKb` | {'int': 386} |
| `xvfbPssKb` | {'int': 386} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 80} |
| `kind` | {'str': 80} |
| `source` | {'str': 80} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=386 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
