# sandbox_telemetry_parse — 2026-12-30 21:47:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3699834 lines=5258
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2388 |
| `process_role_sample` | 2388 |
| `store_fuse_start` | 472 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2388} |
| `chromeGpuPssKb` | {'int': 2388} |
| `chromeOtherPssKb` | {'int': 2388} |
| `chromeProcesses` | {'int': 2388} |
| `chromeProfiles` | {'int': 2388} |
| `chromeRendererMaxPssKb` | {'int': 2388} |
| `chromeRendererPssKb` | {'int': 2388} |
| `chromeRenderers` | {'int': 2388} |
| `chromeTabs` | {'int': 2388} |
| `chromeTabsProbedProfiles` | {'int': 2388} |
| `chromeUtilityPssKb` | {'int': 2388} |
| `desktopPssKb` | {'int': 2388} |
| `hostPssKb` | {'int': 2388} |
| `initMode` | {'str': 2388} |
| `kind` | {'str': 2388} |
| `memAvailableKb` | {'int': 2388} |
| `memTotalKb` | {'int': 2388} |
| `memoryTuning` | {'bool': 2388} |
| `otherPssKb` | {'int': 2388} |
| `processes` | {'int': 2388} |
| `pssFallbackProcesses` | {'int': 2388} |
| `pssShmemKb` | {'int': 2388} |
| `shmemKb` | {'int': 2388} |
| `systemdProcesses` | {'int': 2388} |
| `systemdPssKb` | {'int': 2388} |
| `tmpfsDevShmKb` | {'int': 2388} |
| `tmpfsOtherKb` | {'int': 2388} |
| `tmpfsRunKb` | {'int': 2388} |
| `tmpfsRunUserKb` | {'int': 2388} |
| `tmpfsTailnetKb` | {'int': 2388} |
| `tmpfsTotalUsedKb` | {'int': 2388} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2388} |
| `boundedLogPssKb` | {'int': 2388} |
| `boxNodeOtherPssKb` | {'int': 2388} |
| `boxSystemPssKb` | {'int': 2388} |
| `cookiePersistPssKb` | {'int': 2388} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2388} |
| `desktopOtherPssKb` | {'int': 2388} |
| `egressTunnelPssKb` | {'int': 2388} |
| `execDaemonPrimaryPssKb` | {'int': 2388} |
| `execDaemonWindowProcesses` | {'int': 2388} |
| `execDaemonWindowPssKb` | {'int': 2388} |
| `exitWatchPssKb` | {'int': 2388} |
| `kind` | {'str': 2388} |
| `memoryTuning` | {'bool': 2388} |
| `memoryWatchPssKb` | {'int': 2388} |
| `picomPssKb` | {'int': 2388} |
| `playwrightServerPssKb` | {'int': 2388} |
| `playwrightWorkerPssKb` | {'int': 2388} |
| `sandHostPssKb` | {'int': 2388} |
| `sessionSyncPssKb` | {'int': 2388} |
| `storeFusePssKb` | {'int': 2388} |
| `supervisorPssKb` | {'int': 2388} |
| `systemdJournaldPssKb` | {'int': 2388} |
| `systemdOtherPssKb` | {'int': 2388} |
| `trustAnchorsPssKb` | {'int': 2388} |
| `uaGovernorPssKb` | {'int': 2388} |
| `unrecognizedNodeProcesses` | {'int': 2388} |
| `unrecognizedNodePssKb` | {'int': 2388} |
| `unrecognizedOtherPssKb` | {'int': 2388} |
| `webBotAuthPssKb` | {'int': 2388} |
| `websockifyPssKb` | {'int': 2388} |
| `windowRouterPssKb` | {'int': 2388} |
| `x11vncPssKb` | {'int': 2388} |
| `xfcePanelPssKb` | {'int': 2388} |
| `xfwm4PssKb` | {'int': 2388} |
| `xvfbPssKb` | {'int': 2388} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2388 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
