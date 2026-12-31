# sandbox_telemetry_parse — 2026-12-31 13:44:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4735771 lines=6741
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3056 |
| `process_role_sample` | 3056 |
| `store_fuse_start` | 617 |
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
| `chromeBrowserPssKb` | {'int': 3056} |
| `chromeGpuPssKb` | {'int': 3056} |
| `chromeOtherPssKb` | {'int': 3056} |
| `chromeProcesses` | {'int': 3056} |
| `chromeProfiles` | {'int': 3056} |
| `chromeRendererMaxPssKb` | {'int': 3056} |
| `chromeRendererPssKb` | {'int': 3056} |
| `chromeRenderers` | {'int': 3056} |
| `chromeTabs` | {'int': 3056} |
| `chromeTabsProbedProfiles` | {'int': 3056} |
| `chromeUtilityPssKb` | {'int': 3056} |
| `desktopPssKb` | {'int': 3056} |
| `hostPssKb` | {'int': 3056} |
| `initMode` | {'str': 3056} |
| `kind` | {'str': 3056} |
| `memAvailableKb` | {'int': 3056} |
| `memTotalKb` | {'int': 3056} |
| `memoryTuning` | {'bool': 3056} |
| `otherPssKb` | {'int': 3056} |
| `processes` | {'int': 3056} |
| `pssFallbackProcesses` | {'int': 3056} |
| `pssShmemKb` | {'int': 3056} |
| `shmemKb` | {'int': 3056} |
| `systemdProcesses` | {'int': 3056} |
| `systemdPssKb` | {'int': 3056} |
| `tmpfsDevShmKb` | {'int': 3056} |
| `tmpfsOtherKb` | {'int': 3056} |
| `tmpfsRunKb` | {'int': 3056} |
| `tmpfsRunUserKb` | {'int': 3056} |
| `tmpfsTailnetKb` | {'int': 3056} |
| `tmpfsTotalUsedKb` | {'int': 3056} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3056} |
| `boundedLogPssKb` | {'int': 3056} |
| `boxNodeOtherPssKb` | {'int': 3056} |
| `boxSystemPssKb` | {'int': 3056} |
| `cookiePersistPssKb` | {'int': 3056} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3056} |
| `desktopOtherPssKb` | {'int': 3056} |
| `egressTunnelPssKb` | {'int': 3056} |
| `execDaemonPrimaryPssKb` | {'int': 3056} |
| `execDaemonWindowProcesses` | {'int': 3056} |
| `execDaemonWindowPssKb` | {'int': 3056} |
| `exitWatchPssKb` | {'int': 3056} |
| `kind` | {'str': 3056} |
| `memoryTuning` | {'bool': 3056} |
| `memoryWatchPssKb` | {'int': 3056} |
| `picomPssKb` | {'int': 3056} |
| `playwrightServerPssKb` | {'int': 3056} |
| `playwrightWorkerPssKb` | {'int': 3056} |
| `sandHostPssKb` | {'int': 3056} |
| `sessionSyncPssKb` | {'int': 3056} |
| `storeFusePssKb` | {'int': 3056} |
| `supervisorPssKb` | {'int': 3056} |
| `systemdJournaldPssKb` | {'int': 3056} |
| `systemdOtherPssKb` | {'int': 3056} |
| `trustAnchorsPssKb` | {'int': 3056} |
| `uaGovernorPssKb` | {'int': 3056} |
| `unrecognizedNodeProcesses` | {'int': 3056} |
| `unrecognizedNodePssKb` | {'int': 3056} |
| `unrecognizedOtherPssKb` | {'int': 3056} |
| `webBotAuthPssKb` | {'int': 3056} |
| `websockifyPssKb` | {'int': 3056} |
| `windowRouterPssKb` | {'int': 3056} |
| `x11vncPssKb` | {'int': 3056} |
| `xfcePanelPssKb` | {'int': 3056} |
| `xfwm4PssKb` | {'int': 3056} |
| `xvfbPssKb` | {'int': 3056} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 617} |
| `kind` | {'str': 617} |
| `source` | {'str': 617} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3056 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
