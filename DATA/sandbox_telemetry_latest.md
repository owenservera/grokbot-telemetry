# sandbox_telemetry_parse — 2026-12-31 14:09:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4758992 lines=6774
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3071 |
| `process_role_sample` | 3071 |
| `store_fuse_start` | 620 |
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
| `chromeBrowserPssKb` | {'int': 3071} |
| `chromeGpuPssKb` | {'int': 3071} |
| `chromeOtherPssKb` | {'int': 3071} |
| `chromeProcesses` | {'int': 3071} |
| `chromeProfiles` | {'int': 3071} |
| `chromeRendererMaxPssKb` | {'int': 3071} |
| `chromeRendererPssKb` | {'int': 3071} |
| `chromeRenderers` | {'int': 3071} |
| `chromeTabs` | {'int': 3071} |
| `chromeTabsProbedProfiles` | {'int': 3071} |
| `chromeUtilityPssKb` | {'int': 3071} |
| `desktopPssKb` | {'int': 3071} |
| `hostPssKb` | {'int': 3071} |
| `initMode` | {'str': 3071} |
| `kind` | {'str': 3071} |
| `memAvailableKb` | {'int': 3071} |
| `memTotalKb` | {'int': 3071} |
| `memoryTuning` | {'bool': 3071} |
| `otherPssKb` | {'int': 3071} |
| `processes` | {'int': 3071} |
| `pssFallbackProcesses` | {'int': 3071} |
| `pssShmemKb` | {'int': 3071} |
| `shmemKb` | {'int': 3071} |
| `systemdProcesses` | {'int': 3071} |
| `systemdPssKb` | {'int': 3071} |
| `tmpfsDevShmKb` | {'int': 3071} |
| `tmpfsOtherKb` | {'int': 3071} |
| `tmpfsRunKb` | {'int': 3071} |
| `tmpfsRunUserKb` | {'int': 3071} |
| `tmpfsTailnetKb` | {'int': 3071} |
| `tmpfsTotalUsedKb` | {'int': 3071} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3071} |
| `boundedLogPssKb` | {'int': 3071} |
| `boxNodeOtherPssKb` | {'int': 3071} |
| `boxSystemPssKb` | {'int': 3071} |
| `cookiePersistPssKb` | {'int': 3071} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3071} |
| `desktopOtherPssKb` | {'int': 3071} |
| `egressTunnelPssKb` | {'int': 3071} |
| `execDaemonPrimaryPssKb` | {'int': 3071} |
| `execDaemonWindowProcesses` | {'int': 3071} |
| `execDaemonWindowPssKb` | {'int': 3071} |
| `exitWatchPssKb` | {'int': 3071} |
| `kind` | {'str': 3071} |
| `memoryTuning` | {'bool': 3071} |
| `memoryWatchPssKb` | {'int': 3071} |
| `picomPssKb` | {'int': 3071} |
| `playwrightServerPssKb` | {'int': 3071} |
| `playwrightWorkerPssKb` | {'int': 3071} |
| `sandHostPssKb` | {'int': 3071} |
| `sessionSyncPssKb` | {'int': 3071} |
| `storeFusePssKb` | {'int': 3071} |
| `supervisorPssKb` | {'int': 3071} |
| `systemdJournaldPssKb` | {'int': 3071} |
| `systemdOtherPssKb` | {'int': 3071} |
| `trustAnchorsPssKb` | {'int': 3071} |
| `uaGovernorPssKb` | {'int': 3071} |
| `unrecognizedNodeProcesses` | {'int': 3071} |
| `unrecognizedNodePssKb` | {'int': 3071} |
| `unrecognizedOtherPssKb` | {'int': 3071} |
| `webBotAuthPssKb` | {'int': 3071} |
| `websockifyPssKb` | {'int': 3071} |
| `windowRouterPssKb` | {'int': 3071} |
| `x11vncPssKb` | {'int': 3071} |
| `xfcePanelPssKb` | {'int': 3071} |
| `xfwm4PssKb` | {'int': 3071} |
| `xvfbPssKb` | {'int': 3071} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 620} |
| `kind` | {'str': 620} |
| `source` | {'str': 620} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3071 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
