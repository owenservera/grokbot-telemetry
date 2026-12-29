# sandbox_telemetry_parse — 2026-12-29 09:18:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1275630 lines=1817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 823 |
| `process_role_sample` | 823 |
| `store_fuse_start` | 163 |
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
| `chromeBrowserPssKb` | {'int': 823} |
| `chromeGpuPssKb` | {'int': 823} |
| `chromeOtherPssKb` | {'int': 823} |
| `chromeProcesses` | {'int': 823} |
| `chromeProfiles` | {'int': 823} |
| `chromeRendererMaxPssKb` | {'int': 823} |
| `chromeRendererPssKb` | {'int': 823} |
| `chromeRenderers` | {'int': 823} |
| `chromeTabs` | {'int': 823} |
| `chromeTabsProbedProfiles` | {'int': 823} |
| `chromeUtilityPssKb` | {'int': 823} |
| `desktopPssKb` | {'int': 823} |
| `hostPssKb` | {'int': 823} |
| `initMode` | {'str': 823} |
| `kind` | {'str': 823} |
| `memAvailableKb` | {'int': 823} |
| `memTotalKb` | {'int': 823} |
| `memoryTuning` | {'bool': 823} |
| `otherPssKb` | {'int': 823} |
| `processes` | {'int': 823} |
| `pssFallbackProcesses` | {'int': 823} |
| `pssShmemKb` | {'int': 823} |
| `shmemKb` | {'int': 823} |
| `systemdProcesses` | {'int': 823} |
| `systemdPssKb` | {'int': 823} |
| `tmpfsDevShmKb` | {'int': 823} |
| `tmpfsOtherKb` | {'int': 823} |
| `tmpfsRunKb` | {'int': 823} |
| `tmpfsRunUserKb` | {'int': 823} |
| `tmpfsTailnetKb` | {'int': 823} |
| `tmpfsTotalUsedKb` | {'int': 823} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 823} |
| `boundedLogPssKb` | {'int': 823} |
| `boxNodeOtherPssKb` | {'int': 823} |
| `boxSystemPssKb` | {'int': 823} |
| `cookiePersistPssKb` | {'int': 823} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 823} |
| `desktopOtherPssKb` | {'int': 823} |
| `egressTunnelPssKb` | {'int': 823} |
| `execDaemonPrimaryPssKb` | {'int': 823} |
| `execDaemonWindowProcesses` | {'int': 823} |
| `execDaemonWindowPssKb` | {'int': 823} |
| `exitWatchPssKb` | {'int': 823} |
| `kind` | {'str': 823} |
| `memoryTuning` | {'bool': 823} |
| `memoryWatchPssKb` | {'int': 823} |
| `picomPssKb` | {'int': 823} |
| `playwrightServerPssKb` | {'int': 823} |
| `playwrightWorkerPssKb` | {'int': 823} |
| `sandHostPssKb` | {'int': 823} |
| `sessionSyncPssKb` | {'int': 823} |
| `storeFusePssKb` | {'int': 823} |
| `supervisorPssKb` | {'int': 823} |
| `systemdJournaldPssKb` | {'int': 823} |
| `systemdOtherPssKb` | {'int': 823} |
| `trustAnchorsPssKb` | {'int': 823} |
| `uaGovernorPssKb` | {'int': 823} |
| `unrecognizedNodeProcesses` | {'int': 823} |
| `unrecognizedNodePssKb` | {'int': 823} |
| `unrecognizedOtherPssKb` | {'int': 823} |
| `webBotAuthPssKb` | {'int': 823} |
| `websockifyPssKb` | {'int': 823} |
| `windowRouterPssKb` | {'int': 823} |
| `x11vncPssKb` | {'int': 823} |
| `xfcePanelPssKb` | {'int': 823} |
| `xfwm4PssKb` | {'int': 823} |
| `xvfbPssKb` | {'int': 823} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 163} |
| `kind` | {'str': 163} |
| `source` | {'str': 163} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=823 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
