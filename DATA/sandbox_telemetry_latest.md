# sandbox_telemetry_parse — 2026-12-30 23:25:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3811542 lines=5418
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2460 |
| `process_role_sample` | 2460 |
| `store_fuse_start` | 486 |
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
| `chromeBrowserPssKb` | {'int': 2460} |
| `chromeGpuPssKb` | {'int': 2460} |
| `chromeOtherPssKb` | {'int': 2460} |
| `chromeProcesses` | {'int': 2460} |
| `chromeProfiles` | {'int': 2460} |
| `chromeRendererMaxPssKb` | {'int': 2460} |
| `chromeRendererPssKb` | {'int': 2460} |
| `chromeRenderers` | {'int': 2460} |
| `chromeTabs` | {'int': 2460} |
| `chromeTabsProbedProfiles` | {'int': 2460} |
| `chromeUtilityPssKb` | {'int': 2460} |
| `desktopPssKb` | {'int': 2460} |
| `hostPssKb` | {'int': 2460} |
| `initMode` | {'str': 2460} |
| `kind` | {'str': 2460} |
| `memAvailableKb` | {'int': 2460} |
| `memTotalKb` | {'int': 2460} |
| `memoryTuning` | {'bool': 2460} |
| `otherPssKb` | {'int': 2460} |
| `processes` | {'int': 2460} |
| `pssFallbackProcesses` | {'int': 2460} |
| `pssShmemKb` | {'int': 2460} |
| `shmemKb` | {'int': 2460} |
| `systemdProcesses` | {'int': 2460} |
| `systemdPssKb` | {'int': 2460} |
| `tmpfsDevShmKb` | {'int': 2460} |
| `tmpfsOtherKb` | {'int': 2460} |
| `tmpfsRunKb` | {'int': 2460} |
| `tmpfsRunUserKb` | {'int': 2460} |
| `tmpfsTailnetKb` | {'int': 2460} |
| `tmpfsTotalUsedKb` | {'int': 2460} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2460} |
| `boundedLogPssKb` | {'int': 2460} |
| `boxNodeOtherPssKb` | {'int': 2460} |
| `boxSystemPssKb` | {'int': 2460} |
| `cookiePersistPssKb` | {'int': 2460} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2460} |
| `desktopOtherPssKb` | {'int': 2460} |
| `egressTunnelPssKb` | {'int': 2460} |
| `execDaemonPrimaryPssKb` | {'int': 2460} |
| `execDaemonWindowProcesses` | {'int': 2460} |
| `execDaemonWindowPssKb` | {'int': 2460} |
| `exitWatchPssKb` | {'int': 2460} |
| `kind` | {'str': 2460} |
| `memoryTuning` | {'bool': 2460} |
| `memoryWatchPssKb` | {'int': 2460} |
| `picomPssKb` | {'int': 2460} |
| `playwrightServerPssKb` | {'int': 2460} |
| `playwrightWorkerPssKb` | {'int': 2460} |
| `sandHostPssKb` | {'int': 2460} |
| `sessionSyncPssKb` | {'int': 2460} |
| `storeFusePssKb` | {'int': 2460} |
| `supervisorPssKb` | {'int': 2460} |
| `systemdJournaldPssKb` | {'int': 2460} |
| `systemdOtherPssKb` | {'int': 2460} |
| `trustAnchorsPssKb` | {'int': 2460} |
| `uaGovernorPssKb` | {'int': 2460} |
| `unrecognizedNodeProcesses` | {'int': 2460} |
| `unrecognizedNodePssKb` | {'int': 2460} |
| `unrecognizedOtherPssKb` | {'int': 2460} |
| `webBotAuthPssKb` | {'int': 2460} |
| `websockifyPssKb` | {'int': 2460} |
| `windowRouterPssKb` | {'int': 2460} |
| `x11vncPssKb` | {'int': 2460} |
| `xfcePanelPssKb` | {'int': 2460} |
| `xfwm4PssKb` | {'int': 2460} |
| `xvfbPssKb` | {'int': 2460} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 486} |
| `kind` | {'str': 486} |
| `source` | {'str': 486} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2460 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
