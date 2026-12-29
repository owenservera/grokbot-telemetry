# sandbox_telemetry_parse — 2026-12-29 09:46:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1312693 lines=1868
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 847 |
| `process_role_sample` | 847 |
| `store_fuse_start` | 166 |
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
| `chromeBrowserPssKb` | {'int': 847} |
| `chromeGpuPssKb` | {'int': 847} |
| `chromeOtherPssKb` | {'int': 847} |
| `chromeProcesses` | {'int': 847} |
| `chromeProfiles` | {'int': 847} |
| `chromeRendererMaxPssKb` | {'int': 847} |
| `chromeRendererPssKb` | {'int': 847} |
| `chromeRenderers` | {'int': 847} |
| `chromeTabs` | {'int': 847} |
| `chromeTabsProbedProfiles` | {'int': 847} |
| `chromeUtilityPssKb` | {'int': 847} |
| `desktopPssKb` | {'int': 847} |
| `hostPssKb` | {'int': 847} |
| `initMode` | {'str': 847} |
| `kind` | {'str': 847} |
| `memAvailableKb` | {'int': 847} |
| `memTotalKb` | {'int': 847} |
| `memoryTuning` | {'bool': 847} |
| `otherPssKb` | {'int': 847} |
| `processes` | {'int': 847} |
| `pssFallbackProcesses` | {'int': 847} |
| `pssShmemKb` | {'int': 847} |
| `shmemKb` | {'int': 847} |
| `systemdProcesses` | {'int': 847} |
| `systemdPssKb` | {'int': 847} |
| `tmpfsDevShmKb` | {'int': 847} |
| `tmpfsOtherKb` | {'int': 847} |
| `tmpfsRunKb` | {'int': 847} |
| `tmpfsRunUserKb` | {'int': 847} |
| `tmpfsTailnetKb` | {'int': 847} |
| `tmpfsTotalUsedKb` | {'int': 847} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 847} |
| `boundedLogPssKb` | {'int': 847} |
| `boxNodeOtherPssKb` | {'int': 847} |
| `boxSystemPssKb` | {'int': 847} |
| `cookiePersistPssKb` | {'int': 847} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 847} |
| `desktopOtherPssKb` | {'int': 847} |
| `egressTunnelPssKb` | {'int': 847} |
| `execDaemonPrimaryPssKb` | {'int': 847} |
| `execDaemonWindowProcesses` | {'int': 847} |
| `execDaemonWindowPssKb` | {'int': 847} |
| `exitWatchPssKb` | {'int': 847} |
| `kind` | {'str': 847} |
| `memoryTuning` | {'bool': 847} |
| `memoryWatchPssKb` | {'int': 847} |
| `picomPssKb` | {'int': 847} |
| `playwrightServerPssKb` | {'int': 847} |
| `playwrightWorkerPssKb` | {'int': 847} |
| `sandHostPssKb` | {'int': 847} |
| `sessionSyncPssKb` | {'int': 847} |
| `storeFusePssKb` | {'int': 847} |
| `supervisorPssKb` | {'int': 847} |
| `systemdJournaldPssKb` | {'int': 847} |
| `systemdOtherPssKb` | {'int': 847} |
| `trustAnchorsPssKb` | {'int': 847} |
| `uaGovernorPssKb` | {'int': 847} |
| `unrecognizedNodeProcesses` | {'int': 847} |
| `unrecognizedNodePssKb` | {'int': 847} |
| `unrecognizedOtherPssKb` | {'int': 847} |
| `webBotAuthPssKb` | {'int': 847} |
| `websockifyPssKb` | {'int': 847} |
| `windowRouterPssKb` | {'int': 847} |
| `x11vncPssKb` | {'int': 847} |
| `xfcePanelPssKb` | {'int': 847} |
| `xfwm4PssKb` | {'int': 847} |
| `xvfbPssKb` | {'int': 847} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 166} |
| `kind` | {'str': 166} |
| `source` | {'str': 166} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=847 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
