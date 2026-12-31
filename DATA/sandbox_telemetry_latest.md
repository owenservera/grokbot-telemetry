# sandbox_telemetry_parse — 2026-12-31 19:35:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5094766 lines=7265
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3287 |
| `process_role_sample` | 3287 |
| `store_fuse_start` | 679 |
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
| `chromeBrowserPssKb` | {'int': 3287} |
| `chromeGpuPssKb` | {'int': 3287} |
| `chromeOtherPssKb` | {'int': 3287} |
| `chromeProcesses` | {'int': 3287} |
| `chromeProfiles` | {'int': 3287} |
| `chromeRendererMaxPssKb` | {'int': 3287} |
| `chromeRendererPssKb` | {'int': 3287} |
| `chromeRenderers` | {'int': 3287} |
| `chromeTabs` | {'int': 3287} |
| `chromeTabsProbedProfiles` | {'int': 3287} |
| `chromeUtilityPssKb` | {'int': 3287} |
| `desktopPssKb` | {'int': 3287} |
| `hostPssKb` | {'int': 3287} |
| `initMode` | {'str': 3287} |
| `kind` | {'str': 3287} |
| `memAvailableKb` | {'int': 3287} |
| `memTotalKb` | {'int': 3287} |
| `memoryTuning` | {'bool': 3287} |
| `otherPssKb` | {'int': 3287} |
| `processes` | {'int': 3287} |
| `pssFallbackProcesses` | {'int': 3287} |
| `pssShmemKb` | {'int': 3287} |
| `shmemKb` | {'int': 3287} |
| `systemdProcesses` | {'int': 3287} |
| `systemdPssKb` | {'int': 3287} |
| `tmpfsDevShmKb` | {'int': 3287} |
| `tmpfsOtherKb` | {'int': 3287} |
| `tmpfsRunKb` | {'int': 3287} |
| `tmpfsRunUserKb` | {'int': 3287} |
| `tmpfsTailnetKb` | {'int': 3287} |
| `tmpfsTotalUsedKb` | {'int': 3287} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3287} |
| `boundedLogPssKb` | {'int': 3287} |
| `boxNodeOtherPssKb` | {'int': 3287} |
| `boxSystemPssKb` | {'int': 3287} |
| `cookiePersistPssKb` | {'int': 3287} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3287} |
| `desktopOtherPssKb` | {'int': 3287} |
| `egressTunnelPssKb` | {'int': 3287} |
| `execDaemonPrimaryPssKb` | {'int': 3287} |
| `execDaemonWindowProcesses` | {'int': 3287} |
| `execDaemonWindowPssKb` | {'int': 3287} |
| `exitWatchPssKb` | {'int': 3287} |
| `kind` | {'str': 3287} |
| `memoryTuning` | {'bool': 3287} |
| `memoryWatchPssKb` | {'int': 3287} |
| `picomPssKb` | {'int': 3287} |
| `playwrightServerPssKb` | {'int': 3287} |
| `playwrightWorkerPssKb` | {'int': 3287} |
| `sandHostPssKb` | {'int': 3287} |
| `sessionSyncPssKb` | {'int': 3287} |
| `storeFusePssKb` | {'int': 3287} |
| `supervisorPssKb` | {'int': 3287} |
| `systemdJournaldPssKb` | {'int': 3287} |
| `systemdOtherPssKb` | {'int': 3287} |
| `trustAnchorsPssKb` | {'int': 3287} |
| `uaGovernorPssKb` | {'int': 3287} |
| `unrecognizedNodeProcesses` | {'int': 3287} |
| `unrecognizedNodePssKb` | {'int': 3287} |
| `unrecognizedOtherPssKb` | {'int': 3287} |
| `webBotAuthPssKb` | {'int': 3287} |
| `websockifyPssKb` | {'int': 3287} |
| `windowRouterPssKb` | {'int': 3287} |
| `x11vncPssKb` | {'int': 3287} |
| `xfcePanelPssKb` | {'int': 3287} |
| `xfwm4PssKb` | {'int': 3287} |
| `xvfbPssKb` | {'int': 3287} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 679} |
| `kind` | {'str': 679} |
| `source` | {'str': 679} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3287 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
