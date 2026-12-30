# sandbox_telemetry_parse — 2026-12-30 07:31:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2775659 lines=3936
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1792 |
| `process_role_sample` | 1792 |
| `store_fuse_start` | 344 |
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
| `chromeBrowserPssKb` | {'int': 1792} |
| `chromeGpuPssKb` | {'int': 1792} |
| `chromeOtherPssKb` | {'int': 1792} |
| `chromeProcesses` | {'int': 1792} |
| `chromeProfiles` | {'int': 1792} |
| `chromeRendererMaxPssKb` | {'int': 1792} |
| `chromeRendererPssKb` | {'int': 1792} |
| `chromeRenderers` | {'int': 1792} |
| `chromeTabs` | {'int': 1792} |
| `chromeTabsProbedProfiles` | {'int': 1792} |
| `chromeUtilityPssKb` | {'int': 1792} |
| `desktopPssKb` | {'int': 1792} |
| `hostPssKb` | {'int': 1792} |
| `initMode` | {'str': 1792} |
| `kind` | {'str': 1792} |
| `memAvailableKb` | {'int': 1792} |
| `memTotalKb` | {'int': 1792} |
| `memoryTuning` | {'bool': 1792} |
| `otherPssKb` | {'int': 1792} |
| `processes` | {'int': 1792} |
| `pssFallbackProcesses` | {'int': 1792} |
| `pssShmemKb` | {'int': 1792} |
| `shmemKb` | {'int': 1792} |
| `systemdProcesses` | {'int': 1792} |
| `systemdPssKb` | {'int': 1792} |
| `tmpfsDevShmKb` | {'int': 1792} |
| `tmpfsOtherKb` | {'int': 1792} |
| `tmpfsRunKb` | {'int': 1792} |
| `tmpfsRunUserKb` | {'int': 1792} |
| `tmpfsTailnetKb` | {'int': 1792} |
| `tmpfsTotalUsedKb` | {'int': 1792} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1792} |
| `boundedLogPssKb` | {'int': 1792} |
| `boxNodeOtherPssKb` | {'int': 1792} |
| `boxSystemPssKb` | {'int': 1792} |
| `cookiePersistPssKb` | {'int': 1792} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1792} |
| `desktopOtherPssKb` | {'int': 1792} |
| `egressTunnelPssKb` | {'int': 1792} |
| `execDaemonPrimaryPssKb` | {'int': 1792} |
| `execDaemonWindowProcesses` | {'int': 1792} |
| `execDaemonWindowPssKb` | {'int': 1792} |
| `exitWatchPssKb` | {'int': 1792} |
| `kind` | {'str': 1792} |
| `memoryTuning` | {'bool': 1792} |
| `memoryWatchPssKb` | {'int': 1792} |
| `picomPssKb` | {'int': 1792} |
| `playwrightServerPssKb` | {'int': 1792} |
| `playwrightWorkerPssKb` | {'int': 1792} |
| `sandHostPssKb` | {'int': 1792} |
| `sessionSyncPssKb` | {'int': 1792} |
| `storeFusePssKb` | {'int': 1792} |
| `supervisorPssKb` | {'int': 1792} |
| `systemdJournaldPssKb` | {'int': 1792} |
| `systemdOtherPssKb` | {'int': 1792} |
| `trustAnchorsPssKb` | {'int': 1792} |
| `uaGovernorPssKb` | {'int': 1792} |
| `unrecognizedNodeProcesses` | {'int': 1792} |
| `unrecognizedNodePssKb` | {'int': 1792} |
| `unrecognizedOtherPssKb` | {'int': 1792} |
| `webBotAuthPssKb` | {'int': 1792} |
| `websockifyPssKb` | {'int': 1792} |
| `windowRouterPssKb` | {'int': 1792} |
| `x11vncPssKb` | {'int': 1792} |
| `xfcePanelPssKb` | {'int': 1792} |
| `xfwm4PssKb` | {'int': 1792} |
| `xvfbPssKb` | {'int': 1792} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 344} |
| `kind` | {'str': 344} |
| `source` | {'str': 344} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1792 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
