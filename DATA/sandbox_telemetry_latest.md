# sandbox_telemetry_parse — 2026-12-31 01:29:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3941894 lines=5606
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2544 |
| `process_role_sample` | 2544 |
| `store_fuse_start` | 506 |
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
| `chromeBrowserPssKb` | {'int': 2544} |
| `chromeGpuPssKb` | {'int': 2544} |
| `chromeOtherPssKb` | {'int': 2544} |
| `chromeProcesses` | {'int': 2544} |
| `chromeProfiles` | {'int': 2544} |
| `chromeRendererMaxPssKb` | {'int': 2544} |
| `chromeRendererPssKb` | {'int': 2544} |
| `chromeRenderers` | {'int': 2544} |
| `chromeTabs` | {'int': 2544} |
| `chromeTabsProbedProfiles` | {'int': 2544} |
| `chromeUtilityPssKb` | {'int': 2544} |
| `desktopPssKb` | {'int': 2544} |
| `hostPssKb` | {'int': 2544} |
| `initMode` | {'str': 2544} |
| `kind` | {'str': 2544} |
| `memAvailableKb` | {'int': 2544} |
| `memTotalKb` | {'int': 2544} |
| `memoryTuning` | {'bool': 2544} |
| `otherPssKb` | {'int': 2544} |
| `processes` | {'int': 2544} |
| `pssFallbackProcesses` | {'int': 2544} |
| `pssShmemKb` | {'int': 2544} |
| `shmemKb` | {'int': 2544} |
| `systemdProcesses` | {'int': 2544} |
| `systemdPssKb` | {'int': 2544} |
| `tmpfsDevShmKb` | {'int': 2544} |
| `tmpfsOtherKb` | {'int': 2544} |
| `tmpfsRunKb` | {'int': 2544} |
| `tmpfsRunUserKb` | {'int': 2544} |
| `tmpfsTailnetKb` | {'int': 2544} |
| `tmpfsTotalUsedKb` | {'int': 2544} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2544} |
| `boundedLogPssKb` | {'int': 2544} |
| `boxNodeOtherPssKb` | {'int': 2544} |
| `boxSystemPssKb` | {'int': 2544} |
| `cookiePersistPssKb` | {'int': 2544} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2544} |
| `desktopOtherPssKb` | {'int': 2544} |
| `egressTunnelPssKb` | {'int': 2544} |
| `execDaemonPrimaryPssKb` | {'int': 2544} |
| `execDaemonWindowProcesses` | {'int': 2544} |
| `execDaemonWindowPssKb` | {'int': 2544} |
| `exitWatchPssKb` | {'int': 2544} |
| `kind` | {'str': 2544} |
| `memoryTuning` | {'bool': 2544} |
| `memoryWatchPssKb` | {'int': 2544} |
| `picomPssKb` | {'int': 2544} |
| `playwrightServerPssKb` | {'int': 2544} |
| `playwrightWorkerPssKb` | {'int': 2544} |
| `sandHostPssKb` | {'int': 2544} |
| `sessionSyncPssKb` | {'int': 2544} |
| `storeFusePssKb` | {'int': 2544} |
| `supervisorPssKb` | {'int': 2544} |
| `systemdJournaldPssKb` | {'int': 2544} |
| `systemdOtherPssKb` | {'int': 2544} |
| `trustAnchorsPssKb` | {'int': 2544} |
| `uaGovernorPssKb` | {'int': 2544} |
| `unrecognizedNodeProcesses` | {'int': 2544} |
| `unrecognizedNodePssKb` | {'int': 2544} |
| `unrecognizedOtherPssKb` | {'int': 2544} |
| `webBotAuthPssKb` | {'int': 2544} |
| `websockifyPssKb` | {'int': 2544} |
| `windowRouterPssKb` | {'int': 2544} |
| `x11vncPssKb` | {'int': 2544} |
| `xfcePanelPssKb` | {'int': 2544} |
| `xfwm4PssKb` | {'int': 2544} |
| `xvfbPssKb` | {'int': 2544} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 506} |
| `kind` | {'str': 506} |
| `source` | {'str': 506} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2544 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
