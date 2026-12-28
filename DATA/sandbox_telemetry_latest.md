# sandbox_telemetry_parse — 2026-12-28 22:15:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=530704 lines=764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 342 |
| `process_role_sample` | 342 |
| `store_fuse_start` | 72 |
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
| `chromeBrowserPssKb` | {'int': 342} |
| `chromeGpuPssKb` | {'int': 342} |
| `chromeOtherPssKb` | {'int': 342} |
| `chromeProcesses` | {'int': 342} |
| `chromeProfiles` | {'int': 342} |
| `chromeRendererMaxPssKb` | {'int': 342} |
| `chromeRendererPssKb` | {'int': 342} |
| `chromeRenderers` | {'int': 342} |
| `chromeTabs` | {'int': 342} |
| `chromeTabsProbedProfiles` | {'int': 342} |
| `chromeUtilityPssKb` | {'int': 342} |
| `desktopPssKb` | {'int': 342} |
| `hostPssKb` | {'int': 342} |
| `initMode` | {'str': 342} |
| `kind` | {'str': 342} |
| `memAvailableKb` | {'int': 342} |
| `memTotalKb` | {'int': 342} |
| `memoryTuning` | {'bool': 342} |
| `otherPssKb` | {'int': 342} |
| `processes` | {'int': 342} |
| `pssFallbackProcesses` | {'int': 342} |
| `pssShmemKb` | {'int': 342} |
| `shmemKb` | {'int': 342} |
| `systemdProcesses` | {'int': 342} |
| `systemdPssKb` | {'int': 342} |
| `tmpfsDevShmKb` | {'int': 342} |
| `tmpfsOtherKb` | {'int': 342} |
| `tmpfsRunKb` | {'int': 342} |
| `tmpfsRunUserKb` | {'int': 342} |
| `tmpfsTailnetKb` | {'int': 342} |
| `tmpfsTotalUsedKb` | {'int': 342} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 342} |
| `boundedLogPssKb` | {'int': 342} |
| `boxNodeOtherPssKb` | {'int': 342} |
| `boxSystemPssKb` | {'int': 342} |
| `cookiePersistPssKb` | {'int': 342} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 342} |
| `desktopOtherPssKb` | {'int': 342} |
| `egressTunnelPssKb` | {'int': 342} |
| `execDaemonPrimaryPssKb` | {'int': 342} |
| `execDaemonWindowProcesses` | {'int': 342} |
| `execDaemonWindowPssKb` | {'int': 342} |
| `exitWatchPssKb` | {'int': 342} |
| `kind` | {'str': 342} |
| `memoryTuning` | {'bool': 342} |
| `memoryWatchPssKb` | {'int': 342} |
| `picomPssKb` | {'int': 342} |
| `playwrightServerPssKb` | {'int': 342} |
| `playwrightWorkerPssKb` | {'int': 342} |
| `sandHostPssKb` | {'int': 342} |
| `sessionSyncPssKb` | {'int': 342} |
| `storeFusePssKb` | {'int': 342} |
| `supervisorPssKb` | {'int': 342} |
| `systemdJournaldPssKb` | {'int': 342} |
| `systemdOtherPssKb` | {'int': 342} |
| `trustAnchorsPssKb` | {'int': 342} |
| `uaGovernorPssKb` | {'int': 342} |
| `unrecognizedNodeProcesses` | {'int': 342} |
| `unrecognizedNodePssKb` | {'int': 342} |
| `unrecognizedOtherPssKb` | {'int': 342} |
| `webBotAuthPssKb` | {'int': 342} |
| `websockifyPssKb` | {'int': 342} |
| `windowRouterPssKb` | {'int': 342} |
| `x11vncPssKb` | {'int': 342} |
| `xfcePanelPssKb` | {'int': 342} |
| `xfwm4PssKb` | {'int': 342} |
| `xvfbPssKb` | {'int': 342} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 72} |
| `kind` | {'str': 72} |
| `source` | {'str': 72} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=342 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
