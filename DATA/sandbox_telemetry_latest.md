# sandbox_telemetry_parse — 2026-12-28 15:11:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=61031 lines=92
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 39 |
| `process_role_sample` | 39 |
| `store_fuse_start` | 6 |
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
| `chromeBrowserPssKb` | {'int': 39} |
| `chromeGpuPssKb` | {'int': 39} |
| `chromeOtherPssKb` | {'int': 39} |
| `chromeProcesses` | {'int': 39} |
| `chromeProfiles` | {'int': 39} |
| `chromeRendererMaxPssKb` | {'int': 39} |
| `chromeRendererPssKb` | {'int': 39} |
| `chromeRenderers` | {'int': 39} |
| `chromeTabs` | {'int': 39} |
| `chromeTabsProbedProfiles` | {'int': 39} |
| `chromeUtilityPssKb` | {'int': 39} |
| `desktopPssKb` | {'int': 39} |
| `hostPssKb` | {'int': 39} |
| `initMode` | {'str': 39} |
| `kind` | {'str': 39} |
| `memAvailableKb` | {'int': 39} |
| `memTotalKb` | {'int': 39} |
| `memoryTuning` | {'bool': 39} |
| `otherPssKb` | {'int': 39} |
| `processes` | {'int': 39} |
| `pssFallbackProcesses` | {'int': 39} |
| `pssShmemKb` | {'int': 39} |
| `shmemKb` | {'int': 39} |
| `systemdProcesses` | {'int': 39} |
| `systemdPssKb` | {'int': 39} |
| `tmpfsDevShmKb` | {'int': 39} |
| `tmpfsOtherKb` | {'int': 39} |
| `tmpfsRunKb` | {'int': 39} |
| `tmpfsRunUserKb` | {'int': 39} |
| `tmpfsTailnetKb` | {'int': 39} |
| `tmpfsTotalUsedKb` | {'int': 39} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 39} |
| `boundedLogPssKb` | {'int': 39} |
| `boxNodeOtherPssKb` | {'int': 39} |
| `boxSystemPssKb` | {'int': 39} |
| `cookiePersistPssKb` | {'int': 39} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 39} |
| `desktopOtherPssKb` | {'int': 39} |
| `egressTunnelPssKb` | {'int': 39} |
| `execDaemonPrimaryPssKb` | {'int': 39} |
| `execDaemonWindowProcesses` | {'int': 39} |
| `execDaemonWindowPssKb` | {'int': 39} |
| `exitWatchPssKb` | {'int': 39} |
| `kind` | {'str': 39} |
| `memoryTuning` | {'bool': 39} |
| `memoryWatchPssKb` | {'int': 39} |
| `picomPssKb` | {'int': 39} |
| `playwrightServerPssKb` | {'int': 39} |
| `playwrightWorkerPssKb` | {'int': 39} |
| `sandHostPssKb` | {'int': 39} |
| `sessionSyncPssKb` | {'int': 39} |
| `storeFusePssKb` | {'int': 39} |
| `supervisorPssKb` | {'int': 39} |
| `systemdJournaldPssKb` | {'int': 39} |
| `systemdOtherPssKb` | {'int': 39} |
| `trustAnchorsPssKb` | {'int': 39} |
| `uaGovernorPssKb` | {'int': 39} |
| `unrecognizedNodeProcesses` | {'int': 39} |
| `unrecognizedNodePssKb` | {'int': 39} |
| `unrecognizedOtherPssKb` | {'int': 39} |
| `webBotAuthPssKb` | {'int': 39} |
| `websockifyPssKb` | {'int': 39} |
| `windowRouterPssKb` | {'int': 39} |
| `x11vncPssKb` | {'int': 39} |
| `xfcePanelPssKb` | {'int': 39} |
| `xfwm4PssKb` | {'int': 39} |
| `xvfbPssKb` | {'int': 39} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 6} |
| `kind` | {'str': 6} |
| `source` | {'str': 6} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=39 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
