# sandbox_telemetry_parse — 2026-12-31 05:58:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4230311 lines=6019
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2730 |
| `process_role_sample` | 2730 |
| `store_fuse_start` | 547 |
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
| `chromeBrowserPssKb` | {'int': 2730} |
| `chromeGpuPssKb` | {'int': 2730} |
| `chromeOtherPssKb` | {'int': 2730} |
| `chromeProcesses` | {'int': 2730} |
| `chromeProfiles` | {'int': 2730} |
| `chromeRendererMaxPssKb` | {'int': 2730} |
| `chromeRendererPssKb` | {'int': 2730} |
| `chromeRenderers` | {'int': 2730} |
| `chromeTabs` | {'int': 2730} |
| `chromeTabsProbedProfiles` | {'int': 2730} |
| `chromeUtilityPssKb` | {'int': 2730} |
| `desktopPssKb` | {'int': 2730} |
| `hostPssKb` | {'int': 2730} |
| `initMode` | {'str': 2730} |
| `kind` | {'str': 2730} |
| `memAvailableKb` | {'int': 2730} |
| `memTotalKb` | {'int': 2730} |
| `memoryTuning` | {'bool': 2730} |
| `otherPssKb` | {'int': 2730} |
| `processes` | {'int': 2730} |
| `pssFallbackProcesses` | {'int': 2730} |
| `pssShmemKb` | {'int': 2730} |
| `shmemKb` | {'int': 2730} |
| `systemdProcesses` | {'int': 2730} |
| `systemdPssKb` | {'int': 2730} |
| `tmpfsDevShmKb` | {'int': 2730} |
| `tmpfsOtherKb` | {'int': 2730} |
| `tmpfsRunKb` | {'int': 2730} |
| `tmpfsRunUserKb` | {'int': 2730} |
| `tmpfsTailnetKb` | {'int': 2730} |
| `tmpfsTotalUsedKb` | {'int': 2730} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2730} |
| `boundedLogPssKb` | {'int': 2730} |
| `boxNodeOtherPssKb` | {'int': 2730} |
| `boxSystemPssKb` | {'int': 2730} |
| `cookiePersistPssKb` | {'int': 2730} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2730} |
| `desktopOtherPssKb` | {'int': 2730} |
| `egressTunnelPssKb` | {'int': 2730} |
| `execDaemonPrimaryPssKb` | {'int': 2730} |
| `execDaemonWindowProcesses` | {'int': 2730} |
| `execDaemonWindowPssKb` | {'int': 2730} |
| `exitWatchPssKb` | {'int': 2730} |
| `kind` | {'str': 2730} |
| `memoryTuning` | {'bool': 2730} |
| `memoryWatchPssKb` | {'int': 2730} |
| `picomPssKb` | {'int': 2730} |
| `playwrightServerPssKb` | {'int': 2730} |
| `playwrightWorkerPssKb` | {'int': 2730} |
| `sandHostPssKb` | {'int': 2730} |
| `sessionSyncPssKb` | {'int': 2730} |
| `storeFusePssKb` | {'int': 2730} |
| `supervisorPssKb` | {'int': 2730} |
| `systemdJournaldPssKb` | {'int': 2730} |
| `systemdOtherPssKb` | {'int': 2730} |
| `trustAnchorsPssKb` | {'int': 2730} |
| `uaGovernorPssKb` | {'int': 2730} |
| `unrecognizedNodeProcesses` | {'int': 2730} |
| `unrecognizedNodePssKb` | {'int': 2730} |
| `unrecognizedOtherPssKb` | {'int': 2730} |
| `webBotAuthPssKb` | {'int': 2730} |
| `websockifyPssKb` | {'int': 2730} |
| `windowRouterPssKb` | {'int': 2730} |
| `x11vncPssKb` | {'int': 2730} |
| `xfcePanelPssKb` | {'int': 2730} |
| `xfwm4PssKb` | {'int': 2730} |
| `xvfbPssKb` | {'int': 2730} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 547} |
| `kind` | {'str': 547} |
| `source` | {'str': 547} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2730 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
