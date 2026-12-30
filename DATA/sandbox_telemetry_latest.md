# sandbox_telemetry_parse — 2026-12-30 07:20:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2760307 lines=3916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1782 |
| `process_role_sample` | 1782 |
| `store_fuse_start` | 344 |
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
| `chromeBrowserPssKb` | {'int': 1782} |
| `chromeGpuPssKb` | {'int': 1782} |
| `chromeOtherPssKb` | {'int': 1782} |
| `chromeProcesses` | {'int': 1782} |
| `chromeProfiles` | {'int': 1782} |
| `chromeRendererMaxPssKb` | {'int': 1782} |
| `chromeRendererPssKb` | {'int': 1782} |
| `chromeRenderers` | {'int': 1782} |
| `chromeTabs` | {'int': 1782} |
| `chromeTabsProbedProfiles` | {'int': 1782} |
| `chromeUtilityPssKb` | {'int': 1782} |
| `desktopPssKb` | {'int': 1782} |
| `hostPssKb` | {'int': 1782} |
| `initMode` | {'str': 1782} |
| `kind` | {'str': 1782} |
| `memAvailableKb` | {'int': 1782} |
| `memTotalKb` | {'int': 1782} |
| `memoryTuning` | {'bool': 1782} |
| `otherPssKb` | {'int': 1782} |
| `processes` | {'int': 1782} |
| `pssFallbackProcesses` | {'int': 1782} |
| `pssShmemKb` | {'int': 1782} |
| `shmemKb` | {'int': 1782} |
| `systemdProcesses` | {'int': 1782} |
| `systemdPssKb` | {'int': 1782} |
| `tmpfsDevShmKb` | {'int': 1782} |
| `tmpfsOtherKb` | {'int': 1782} |
| `tmpfsRunKb` | {'int': 1782} |
| `tmpfsRunUserKb` | {'int': 1782} |
| `tmpfsTailnetKb` | {'int': 1782} |
| `tmpfsTotalUsedKb` | {'int': 1782} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1782} |
| `boundedLogPssKb` | {'int': 1782} |
| `boxNodeOtherPssKb` | {'int': 1782} |
| `boxSystemPssKb` | {'int': 1782} |
| `cookiePersistPssKb` | {'int': 1782} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1782} |
| `desktopOtherPssKb` | {'int': 1782} |
| `egressTunnelPssKb` | {'int': 1782} |
| `execDaemonPrimaryPssKb` | {'int': 1782} |
| `execDaemonWindowProcesses` | {'int': 1782} |
| `execDaemonWindowPssKb` | {'int': 1782} |
| `exitWatchPssKb` | {'int': 1782} |
| `kind` | {'str': 1782} |
| `memoryTuning` | {'bool': 1782} |
| `memoryWatchPssKb` | {'int': 1782} |
| `picomPssKb` | {'int': 1782} |
| `playwrightServerPssKb` | {'int': 1782} |
| `playwrightWorkerPssKb` | {'int': 1782} |
| `sandHostPssKb` | {'int': 1782} |
| `sessionSyncPssKb` | {'int': 1782} |
| `storeFusePssKb` | {'int': 1782} |
| `supervisorPssKb` | {'int': 1782} |
| `systemdJournaldPssKb` | {'int': 1782} |
| `systemdOtherPssKb` | {'int': 1782} |
| `trustAnchorsPssKb` | {'int': 1782} |
| `uaGovernorPssKb` | {'int': 1782} |
| `unrecognizedNodeProcesses` | {'int': 1782} |
| `unrecognizedNodePssKb` | {'int': 1782} |
| `unrecognizedOtherPssKb` | {'int': 1782} |
| `webBotAuthPssKb` | {'int': 1782} |
| `websockifyPssKb` | {'int': 1782} |
| `windowRouterPssKb` | {'int': 1782} |
| `x11vncPssKb` | {'int': 1782} |
| `xfcePanelPssKb` | {'int': 1782} |
| `xfwm4PssKb` | {'int': 1782} |
| `xvfbPssKb` | {'int': 1782} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 344} |
| `kind` | {'str': 344} |
| `source` | {'str': 344} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1782 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
