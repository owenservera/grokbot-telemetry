# sandbox_telemetry_parse — 2026-12-29 06:59:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1131865 lines=1616
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 730 |
| `process_role_sample` | 730 |
| `store_fuse_start` | 148 |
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
| `chromeBrowserPssKb` | {'int': 730} |
| `chromeGpuPssKb` | {'int': 730} |
| `chromeOtherPssKb` | {'int': 730} |
| `chromeProcesses` | {'int': 730} |
| `chromeProfiles` | {'int': 730} |
| `chromeRendererMaxPssKb` | {'int': 730} |
| `chromeRendererPssKb` | {'int': 730} |
| `chromeRenderers` | {'int': 730} |
| `chromeTabs` | {'int': 730} |
| `chromeTabsProbedProfiles` | {'int': 730} |
| `chromeUtilityPssKb` | {'int': 730} |
| `desktopPssKb` | {'int': 730} |
| `hostPssKb` | {'int': 730} |
| `initMode` | {'str': 730} |
| `kind` | {'str': 730} |
| `memAvailableKb` | {'int': 730} |
| `memTotalKb` | {'int': 730} |
| `memoryTuning` | {'bool': 730} |
| `otherPssKb` | {'int': 730} |
| `processes` | {'int': 730} |
| `pssFallbackProcesses` | {'int': 730} |
| `pssShmemKb` | {'int': 730} |
| `shmemKb` | {'int': 730} |
| `systemdProcesses` | {'int': 730} |
| `systemdPssKb` | {'int': 730} |
| `tmpfsDevShmKb` | {'int': 730} |
| `tmpfsOtherKb` | {'int': 730} |
| `tmpfsRunKb` | {'int': 730} |
| `tmpfsRunUserKb` | {'int': 730} |
| `tmpfsTailnetKb` | {'int': 730} |
| `tmpfsTotalUsedKb` | {'int': 730} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 730} |
| `boundedLogPssKb` | {'int': 730} |
| `boxNodeOtherPssKb` | {'int': 730} |
| `boxSystemPssKb` | {'int': 730} |
| `cookiePersistPssKb` | {'int': 730} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 730} |
| `desktopOtherPssKb` | {'int': 730} |
| `egressTunnelPssKb` | {'int': 730} |
| `execDaemonPrimaryPssKb` | {'int': 730} |
| `execDaemonWindowProcesses` | {'int': 730} |
| `execDaemonWindowPssKb` | {'int': 730} |
| `exitWatchPssKb` | {'int': 730} |
| `kind` | {'str': 730} |
| `memoryTuning` | {'bool': 730} |
| `memoryWatchPssKb` | {'int': 730} |
| `picomPssKb` | {'int': 730} |
| `playwrightServerPssKb` | {'int': 730} |
| `playwrightWorkerPssKb` | {'int': 730} |
| `sandHostPssKb` | {'int': 730} |
| `sessionSyncPssKb` | {'int': 730} |
| `storeFusePssKb` | {'int': 730} |
| `supervisorPssKb` | {'int': 730} |
| `systemdJournaldPssKb` | {'int': 730} |
| `systemdOtherPssKb` | {'int': 730} |
| `trustAnchorsPssKb` | {'int': 730} |
| `uaGovernorPssKb` | {'int': 730} |
| `unrecognizedNodeProcesses` | {'int': 730} |
| `unrecognizedNodePssKb` | {'int': 730} |
| `unrecognizedOtherPssKb` | {'int': 730} |
| `webBotAuthPssKb` | {'int': 730} |
| `websockifyPssKb` | {'int': 730} |
| `windowRouterPssKb` | {'int': 730} |
| `x11vncPssKb` | {'int': 730} |
| `xfcePanelPssKb` | {'int': 730} |
| `xfwm4PssKb` | {'int': 730} |
| `xvfbPssKb` | {'int': 730} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 148} |
| `kind` | {'str': 148} |
| `source` | {'str': 148} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=730 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
