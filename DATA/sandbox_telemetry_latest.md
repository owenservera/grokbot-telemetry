# sandbox_telemetry_parse — 2026-12-28 22:47:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=571057 lines=822
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 368 |
| `process_role_sample` | 368 |
| `store_fuse_start` | 78 |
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
| `chromeBrowserPssKb` | {'int': 368} |
| `chromeGpuPssKb` | {'int': 368} |
| `chromeOtherPssKb` | {'int': 368} |
| `chromeProcesses` | {'int': 368} |
| `chromeProfiles` | {'int': 368} |
| `chromeRendererMaxPssKb` | {'int': 368} |
| `chromeRendererPssKb` | {'int': 368} |
| `chromeRenderers` | {'int': 368} |
| `chromeTabs` | {'int': 368} |
| `chromeTabsProbedProfiles` | {'int': 368} |
| `chromeUtilityPssKb` | {'int': 368} |
| `desktopPssKb` | {'int': 368} |
| `hostPssKb` | {'int': 368} |
| `initMode` | {'str': 368} |
| `kind` | {'str': 368} |
| `memAvailableKb` | {'int': 368} |
| `memTotalKb` | {'int': 368} |
| `memoryTuning` | {'bool': 368} |
| `otherPssKb` | {'int': 368} |
| `processes` | {'int': 368} |
| `pssFallbackProcesses` | {'int': 368} |
| `pssShmemKb` | {'int': 368} |
| `shmemKb` | {'int': 368} |
| `systemdProcesses` | {'int': 368} |
| `systemdPssKb` | {'int': 368} |
| `tmpfsDevShmKb` | {'int': 368} |
| `tmpfsOtherKb` | {'int': 368} |
| `tmpfsRunKb` | {'int': 368} |
| `tmpfsRunUserKb` | {'int': 368} |
| `tmpfsTailnetKb` | {'int': 368} |
| `tmpfsTotalUsedKb` | {'int': 368} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 368} |
| `boundedLogPssKb` | {'int': 368} |
| `boxNodeOtherPssKb` | {'int': 368} |
| `boxSystemPssKb` | {'int': 368} |
| `cookiePersistPssKb` | {'int': 368} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 368} |
| `desktopOtherPssKb` | {'int': 368} |
| `egressTunnelPssKb` | {'int': 368} |
| `execDaemonPrimaryPssKb` | {'int': 368} |
| `execDaemonWindowProcesses` | {'int': 368} |
| `execDaemonWindowPssKb` | {'int': 368} |
| `exitWatchPssKb` | {'int': 368} |
| `kind` | {'str': 368} |
| `memoryTuning` | {'bool': 368} |
| `memoryWatchPssKb` | {'int': 368} |
| `picomPssKb` | {'int': 368} |
| `playwrightServerPssKb` | {'int': 368} |
| `playwrightWorkerPssKb` | {'int': 368} |
| `sandHostPssKb` | {'int': 368} |
| `sessionSyncPssKb` | {'int': 368} |
| `storeFusePssKb` | {'int': 368} |
| `supervisorPssKb` | {'int': 368} |
| `systemdJournaldPssKb` | {'int': 368} |
| `systemdOtherPssKb` | {'int': 368} |
| `trustAnchorsPssKb` | {'int': 368} |
| `uaGovernorPssKb` | {'int': 368} |
| `unrecognizedNodeProcesses` | {'int': 368} |
| `unrecognizedNodePssKb` | {'int': 368} |
| `unrecognizedOtherPssKb` | {'int': 368} |
| `webBotAuthPssKb` | {'int': 368} |
| `websockifyPssKb` | {'int': 368} |
| `windowRouterPssKb` | {'int': 368} |
| `x11vncPssKb` | {'int': 368} |
| `xfcePanelPssKb` | {'int': 368} |
| `xfwm4PssKb` | {'int': 368} |
| `xvfbPssKb` | {'int': 368} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 78} |
| `kind` | {'str': 78} |
| `source` | {'str': 78} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=368 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
