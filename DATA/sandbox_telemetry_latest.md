# sandbox_telemetry_parse — 2026-12-29 17:11:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1799261 lines=2564
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1161 |
| `process_role_sample` | 1161 |
| `store_fuse_start` | 234 |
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
| `chromeBrowserPssKb` | {'int': 1161} |
| `chromeGpuPssKb` | {'int': 1161} |
| `chromeOtherPssKb` | {'int': 1161} |
| `chromeProcesses` | {'int': 1161} |
| `chromeProfiles` | {'int': 1161} |
| `chromeRendererMaxPssKb` | {'int': 1161} |
| `chromeRendererPssKb` | {'int': 1161} |
| `chromeRenderers` | {'int': 1161} |
| `chromeTabs` | {'int': 1161} |
| `chromeTabsProbedProfiles` | {'int': 1161} |
| `chromeUtilityPssKb` | {'int': 1161} |
| `desktopPssKb` | {'int': 1161} |
| `hostPssKb` | {'int': 1161} |
| `initMode` | {'str': 1161} |
| `kind` | {'str': 1161} |
| `memAvailableKb` | {'int': 1161} |
| `memTotalKb` | {'int': 1161} |
| `memoryTuning` | {'bool': 1161} |
| `otherPssKb` | {'int': 1161} |
| `processes` | {'int': 1161} |
| `pssFallbackProcesses` | {'int': 1161} |
| `pssShmemKb` | {'int': 1161} |
| `shmemKb` | {'int': 1161} |
| `systemdProcesses` | {'int': 1161} |
| `systemdPssKb` | {'int': 1161} |
| `tmpfsDevShmKb` | {'int': 1161} |
| `tmpfsOtherKb` | {'int': 1161} |
| `tmpfsRunKb` | {'int': 1161} |
| `tmpfsRunUserKb` | {'int': 1161} |
| `tmpfsTailnetKb` | {'int': 1161} |
| `tmpfsTotalUsedKb` | {'int': 1161} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1161} |
| `boundedLogPssKb` | {'int': 1161} |
| `boxNodeOtherPssKb` | {'int': 1161} |
| `boxSystemPssKb` | {'int': 1161} |
| `cookiePersistPssKb` | {'int': 1161} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1161} |
| `desktopOtherPssKb` | {'int': 1161} |
| `egressTunnelPssKb` | {'int': 1161} |
| `execDaemonPrimaryPssKb` | {'int': 1161} |
| `execDaemonWindowProcesses` | {'int': 1161} |
| `execDaemonWindowPssKb` | {'int': 1161} |
| `exitWatchPssKb` | {'int': 1161} |
| `kind` | {'str': 1161} |
| `memoryTuning` | {'bool': 1161} |
| `memoryWatchPssKb` | {'int': 1161} |
| `picomPssKb` | {'int': 1161} |
| `playwrightServerPssKb` | {'int': 1161} |
| `playwrightWorkerPssKb` | {'int': 1161} |
| `sandHostPssKb` | {'int': 1161} |
| `sessionSyncPssKb` | {'int': 1161} |
| `storeFusePssKb` | {'int': 1161} |
| `supervisorPssKb` | {'int': 1161} |
| `systemdJournaldPssKb` | {'int': 1161} |
| `systemdOtherPssKb` | {'int': 1161} |
| `trustAnchorsPssKb` | {'int': 1161} |
| `uaGovernorPssKb` | {'int': 1161} |
| `unrecognizedNodeProcesses` | {'int': 1161} |
| `unrecognizedNodePssKb` | {'int': 1161} |
| `unrecognizedOtherPssKb` | {'int': 1161} |
| `webBotAuthPssKb` | {'int': 1161} |
| `websockifyPssKb` | {'int': 1161} |
| `windowRouterPssKb` | {'int': 1161} |
| `x11vncPssKb` | {'int': 1161} |
| `xfcePanelPssKb` | {'int': 1161} |
| `xfwm4PssKb` | {'int': 1161} |
| `xvfbPssKb` | {'int': 1161} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 234} |
| `kind` | {'str': 234} |
| `source` | {'str': 234} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1161 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
