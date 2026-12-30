# sandbox_telemetry_parse — 2026-12-30 22:31:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3754166 lines=5336
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2423 |
| `process_role_sample` | 2423 |
| `store_fuse_start` | 478 |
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
| `chromeBrowserPssKb` | {'int': 2423} |
| `chromeGpuPssKb` | {'int': 2423} |
| `chromeOtherPssKb` | {'int': 2423} |
| `chromeProcesses` | {'int': 2423} |
| `chromeProfiles` | {'int': 2423} |
| `chromeRendererMaxPssKb` | {'int': 2423} |
| `chromeRendererPssKb` | {'int': 2423} |
| `chromeRenderers` | {'int': 2423} |
| `chromeTabs` | {'int': 2423} |
| `chromeTabsProbedProfiles` | {'int': 2423} |
| `chromeUtilityPssKb` | {'int': 2423} |
| `desktopPssKb` | {'int': 2423} |
| `hostPssKb` | {'int': 2423} |
| `initMode` | {'str': 2423} |
| `kind` | {'str': 2423} |
| `memAvailableKb` | {'int': 2423} |
| `memTotalKb` | {'int': 2423} |
| `memoryTuning` | {'bool': 2423} |
| `otherPssKb` | {'int': 2423} |
| `processes` | {'int': 2423} |
| `pssFallbackProcesses` | {'int': 2423} |
| `pssShmemKb` | {'int': 2423} |
| `shmemKb` | {'int': 2423} |
| `systemdProcesses` | {'int': 2423} |
| `systemdPssKb` | {'int': 2423} |
| `tmpfsDevShmKb` | {'int': 2423} |
| `tmpfsOtherKb` | {'int': 2423} |
| `tmpfsRunKb` | {'int': 2423} |
| `tmpfsRunUserKb` | {'int': 2423} |
| `tmpfsTailnetKb` | {'int': 2423} |
| `tmpfsTotalUsedKb` | {'int': 2423} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2423} |
| `boundedLogPssKb` | {'int': 2423} |
| `boxNodeOtherPssKb` | {'int': 2423} |
| `boxSystemPssKb` | {'int': 2423} |
| `cookiePersistPssKb` | {'int': 2423} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2423} |
| `desktopOtherPssKb` | {'int': 2423} |
| `egressTunnelPssKb` | {'int': 2423} |
| `execDaemonPrimaryPssKb` | {'int': 2423} |
| `execDaemonWindowProcesses` | {'int': 2423} |
| `execDaemonWindowPssKb` | {'int': 2423} |
| `exitWatchPssKb` | {'int': 2423} |
| `kind` | {'str': 2423} |
| `memoryTuning` | {'bool': 2423} |
| `memoryWatchPssKb` | {'int': 2423} |
| `picomPssKb` | {'int': 2423} |
| `playwrightServerPssKb` | {'int': 2423} |
| `playwrightWorkerPssKb` | {'int': 2423} |
| `sandHostPssKb` | {'int': 2423} |
| `sessionSyncPssKb` | {'int': 2423} |
| `storeFusePssKb` | {'int': 2423} |
| `supervisorPssKb` | {'int': 2423} |
| `systemdJournaldPssKb` | {'int': 2423} |
| `systemdOtherPssKb` | {'int': 2423} |
| `trustAnchorsPssKb` | {'int': 2423} |
| `uaGovernorPssKb` | {'int': 2423} |
| `unrecognizedNodeProcesses` | {'int': 2423} |
| `unrecognizedNodePssKb` | {'int': 2423} |
| `unrecognizedOtherPssKb` | {'int': 2423} |
| `webBotAuthPssKb` | {'int': 2423} |
| `websockifyPssKb` | {'int': 2423} |
| `windowRouterPssKb` | {'int': 2423} |
| `x11vncPssKb` | {'int': 2423} |
| `xfcePanelPssKb` | {'int': 2423} |
| `xfwm4PssKb` | {'int': 2423} |
| `xvfbPssKb` | {'int': 2423} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 478} |
| `kind` | {'str': 478} |
| `source` | {'str': 478} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2423 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
