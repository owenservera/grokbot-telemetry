# sandbox_telemetry_parse — 2026-12-30 21:16:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3661114 lines=5203
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2363 |
| `process_role_sample` | 2363 |
| `store_fuse_start` | 467 |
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
| `chromeBrowserPssKb` | {'int': 2363} |
| `chromeGpuPssKb` | {'int': 2363} |
| `chromeOtherPssKb` | {'int': 2363} |
| `chromeProcesses` | {'int': 2363} |
| `chromeProfiles` | {'int': 2363} |
| `chromeRendererMaxPssKb` | {'int': 2363} |
| `chromeRendererPssKb` | {'int': 2363} |
| `chromeRenderers` | {'int': 2363} |
| `chromeTabs` | {'int': 2363} |
| `chromeTabsProbedProfiles` | {'int': 2363} |
| `chromeUtilityPssKb` | {'int': 2363} |
| `desktopPssKb` | {'int': 2363} |
| `hostPssKb` | {'int': 2363} |
| `initMode` | {'str': 2363} |
| `kind` | {'str': 2363} |
| `memAvailableKb` | {'int': 2363} |
| `memTotalKb` | {'int': 2363} |
| `memoryTuning` | {'bool': 2363} |
| `otherPssKb` | {'int': 2363} |
| `processes` | {'int': 2363} |
| `pssFallbackProcesses` | {'int': 2363} |
| `pssShmemKb` | {'int': 2363} |
| `shmemKb` | {'int': 2363} |
| `systemdProcesses` | {'int': 2363} |
| `systemdPssKb` | {'int': 2363} |
| `tmpfsDevShmKb` | {'int': 2363} |
| `tmpfsOtherKb` | {'int': 2363} |
| `tmpfsRunKb` | {'int': 2363} |
| `tmpfsRunUserKb` | {'int': 2363} |
| `tmpfsTailnetKb` | {'int': 2363} |
| `tmpfsTotalUsedKb` | {'int': 2363} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2363} |
| `boundedLogPssKb` | {'int': 2363} |
| `boxNodeOtherPssKb` | {'int': 2363} |
| `boxSystemPssKb` | {'int': 2363} |
| `cookiePersistPssKb` | {'int': 2363} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2363} |
| `desktopOtherPssKb` | {'int': 2363} |
| `egressTunnelPssKb` | {'int': 2363} |
| `execDaemonPrimaryPssKb` | {'int': 2363} |
| `execDaemonWindowProcesses` | {'int': 2363} |
| `execDaemonWindowPssKb` | {'int': 2363} |
| `exitWatchPssKb` | {'int': 2363} |
| `kind` | {'str': 2363} |
| `memoryTuning` | {'bool': 2363} |
| `memoryWatchPssKb` | {'int': 2363} |
| `picomPssKb` | {'int': 2363} |
| `playwrightServerPssKb` | {'int': 2363} |
| `playwrightWorkerPssKb` | {'int': 2363} |
| `sandHostPssKb` | {'int': 2363} |
| `sessionSyncPssKb` | {'int': 2363} |
| `storeFusePssKb` | {'int': 2363} |
| `supervisorPssKb` | {'int': 2363} |
| `systemdJournaldPssKb` | {'int': 2363} |
| `systemdOtherPssKb` | {'int': 2363} |
| `trustAnchorsPssKb` | {'int': 2363} |
| `uaGovernorPssKb` | {'int': 2363} |
| `unrecognizedNodeProcesses` | {'int': 2363} |
| `unrecognizedNodePssKb` | {'int': 2363} |
| `unrecognizedOtherPssKb` | {'int': 2363} |
| `webBotAuthPssKb` | {'int': 2363} |
| `websockifyPssKb` | {'int': 2363} |
| `windowRouterPssKb` | {'int': 2363} |
| `x11vncPssKb` | {'int': 2363} |
| `xfcePanelPssKb` | {'int': 2363} |
| `xfwm4PssKb` | {'int': 2363} |
| `xvfbPssKb` | {'int': 2363} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 467} |
| `kind` | {'str': 467} |
| `source` | {'str': 467} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2363 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
