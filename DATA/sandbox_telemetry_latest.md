# sandbox_telemetry_parse — 2026-12-30 17:19:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3412908 lines=4847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2203 |
| `process_role_sample` | 2203 |
| `store_fuse_start` | 433 |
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
| `chromeBrowserPssKb` | {'int': 2203} |
| `chromeGpuPssKb` | {'int': 2203} |
| `chromeOtherPssKb` | {'int': 2203} |
| `chromeProcesses` | {'int': 2203} |
| `chromeProfiles` | {'int': 2203} |
| `chromeRendererMaxPssKb` | {'int': 2203} |
| `chromeRendererPssKb` | {'int': 2203} |
| `chromeRenderers` | {'int': 2203} |
| `chromeTabs` | {'int': 2203} |
| `chromeTabsProbedProfiles` | {'int': 2203} |
| `chromeUtilityPssKb` | {'int': 2203} |
| `desktopPssKb` | {'int': 2203} |
| `hostPssKb` | {'int': 2203} |
| `initMode` | {'str': 2203} |
| `kind` | {'str': 2203} |
| `memAvailableKb` | {'int': 2203} |
| `memTotalKb` | {'int': 2203} |
| `memoryTuning` | {'bool': 2203} |
| `otherPssKb` | {'int': 2203} |
| `processes` | {'int': 2203} |
| `pssFallbackProcesses` | {'int': 2203} |
| `pssShmemKb` | {'int': 2203} |
| `shmemKb` | {'int': 2203} |
| `systemdProcesses` | {'int': 2203} |
| `systemdPssKb` | {'int': 2203} |
| `tmpfsDevShmKb` | {'int': 2203} |
| `tmpfsOtherKb` | {'int': 2203} |
| `tmpfsRunKb` | {'int': 2203} |
| `tmpfsRunUserKb` | {'int': 2203} |
| `tmpfsTailnetKb` | {'int': 2203} |
| `tmpfsTotalUsedKb` | {'int': 2203} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2203} |
| `boundedLogPssKb` | {'int': 2203} |
| `boxNodeOtherPssKb` | {'int': 2203} |
| `boxSystemPssKb` | {'int': 2203} |
| `cookiePersistPssKb` | {'int': 2203} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2203} |
| `desktopOtherPssKb` | {'int': 2203} |
| `egressTunnelPssKb` | {'int': 2203} |
| `execDaemonPrimaryPssKb` | {'int': 2203} |
| `execDaemonWindowProcesses` | {'int': 2203} |
| `execDaemonWindowPssKb` | {'int': 2203} |
| `exitWatchPssKb` | {'int': 2203} |
| `kind` | {'str': 2203} |
| `memoryTuning` | {'bool': 2203} |
| `memoryWatchPssKb` | {'int': 2203} |
| `picomPssKb` | {'int': 2203} |
| `playwrightServerPssKb` | {'int': 2203} |
| `playwrightWorkerPssKb` | {'int': 2203} |
| `sandHostPssKb` | {'int': 2203} |
| `sessionSyncPssKb` | {'int': 2203} |
| `storeFusePssKb` | {'int': 2203} |
| `supervisorPssKb` | {'int': 2203} |
| `systemdJournaldPssKb` | {'int': 2203} |
| `systemdOtherPssKb` | {'int': 2203} |
| `trustAnchorsPssKb` | {'int': 2203} |
| `uaGovernorPssKb` | {'int': 2203} |
| `unrecognizedNodeProcesses` | {'int': 2203} |
| `unrecognizedNodePssKb` | {'int': 2203} |
| `unrecognizedOtherPssKb` | {'int': 2203} |
| `webBotAuthPssKb` | {'int': 2203} |
| `websockifyPssKb` | {'int': 2203} |
| `windowRouterPssKb` | {'int': 2203} |
| `x11vncPssKb` | {'int': 2203} |
| `xfcePanelPssKb` | {'int': 2203} |
| `xfwm4PssKb` | {'int': 2203} |
| `xvfbPssKb` | {'int': 2203} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 433} |
| `kind` | {'str': 433} |
| `source` | {'str': 433} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2203 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
