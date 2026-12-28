# sandbox_telemetry_parse — 2026-12-28 16:47:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=167834 lines=243
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 108 |
| `process_role_sample` | 108 |
| `store_fuse_start` | 19 |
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
| `chromeBrowserPssKb` | {'int': 108} |
| `chromeGpuPssKb` | {'int': 108} |
| `chromeOtherPssKb` | {'int': 108} |
| `chromeProcesses` | {'int': 108} |
| `chromeProfiles` | {'int': 108} |
| `chromeRendererMaxPssKb` | {'int': 108} |
| `chromeRendererPssKb` | {'int': 108} |
| `chromeRenderers` | {'int': 108} |
| `chromeTabs` | {'int': 108} |
| `chromeTabsProbedProfiles` | {'int': 108} |
| `chromeUtilityPssKb` | {'int': 108} |
| `desktopPssKb` | {'int': 108} |
| `hostPssKb` | {'int': 108} |
| `initMode` | {'str': 108} |
| `kind` | {'str': 108} |
| `memAvailableKb` | {'int': 108} |
| `memTotalKb` | {'int': 108} |
| `memoryTuning` | {'bool': 108} |
| `otherPssKb` | {'int': 108} |
| `processes` | {'int': 108} |
| `pssFallbackProcesses` | {'int': 108} |
| `pssShmemKb` | {'int': 108} |
| `shmemKb` | {'int': 108} |
| `systemdProcesses` | {'int': 108} |
| `systemdPssKb` | {'int': 108} |
| `tmpfsDevShmKb` | {'int': 108} |
| `tmpfsOtherKb` | {'int': 108} |
| `tmpfsRunKb` | {'int': 108} |
| `tmpfsRunUserKb` | {'int': 108} |
| `tmpfsTailnetKb` | {'int': 108} |
| `tmpfsTotalUsedKb` | {'int': 108} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 108} |
| `boundedLogPssKb` | {'int': 108} |
| `boxNodeOtherPssKb` | {'int': 108} |
| `boxSystemPssKb` | {'int': 108} |
| `cookiePersistPssKb` | {'int': 108} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 108} |
| `desktopOtherPssKb` | {'int': 108} |
| `egressTunnelPssKb` | {'int': 108} |
| `execDaemonPrimaryPssKb` | {'int': 108} |
| `execDaemonWindowProcesses` | {'int': 108} |
| `execDaemonWindowPssKb` | {'int': 108} |
| `exitWatchPssKb` | {'int': 108} |
| `kind` | {'str': 108} |
| `memoryTuning` | {'bool': 108} |
| `memoryWatchPssKb` | {'int': 108} |
| `picomPssKb` | {'int': 108} |
| `playwrightServerPssKb` | {'int': 108} |
| `playwrightWorkerPssKb` | {'int': 108} |
| `sandHostPssKb` | {'int': 108} |
| `sessionSyncPssKb` | {'int': 108} |
| `storeFusePssKb` | {'int': 108} |
| `supervisorPssKb` | {'int': 108} |
| `systemdJournaldPssKb` | {'int': 108} |
| `systemdOtherPssKb` | {'int': 108} |
| `trustAnchorsPssKb` | {'int': 108} |
| `uaGovernorPssKb` | {'int': 108} |
| `unrecognizedNodeProcesses` | {'int': 108} |
| `unrecognizedNodePssKb` | {'int': 108} |
| `unrecognizedOtherPssKb` | {'int': 108} |
| `webBotAuthPssKb` | {'int': 108} |
| `websockifyPssKb` | {'int': 108} |
| `windowRouterPssKb` | {'int': 108} |
| `x11vncPssKb` | {'int': 108} |
| `xfcePanelPssKb` | {'int': 108} |
| `xfwm4PssKb` | {'int': 108} |
| `xvfbPssKb` | {'int': 108} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 19} |
| `kind` | {'str': 19} |
| `source` | {'str': 19} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=108 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
