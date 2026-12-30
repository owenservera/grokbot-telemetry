# sandbox_telemetry_parse — 2026-12-30 20:29:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3611382 lines=5131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2331 |
| `process_role_sample` | 2331 |
| `store_fuse_start` | 459 |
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
| `chromeBrowserPssKb` | {'int': 2331} |
| `chromeGpuPssKb` | {'int': 2331} |
| `chromeOtherPssKb` | {'int': 2331} |
| `chromeProcesses` | {'int': 2331} |
| `chromeProfiles` | {'int': 2331} |
| `chromeRendererMaxPssKb` | {'int': 2331} |
| `chromeRendererPssKb` | {'int': 2331} |
| `chromeRenderers` | {'int': 2331} |
| `chromeTabs` | {'int': 2331} |
| `chromeTabsProbedProfiles` | {'int': 2331} |
| `chromeUtilityPssKb` | {'int': 2331} |
| `desktopPssKb` | {'int': 2331} |
| `hostPssKb` | {'int': 2331} |
| `initMode` | {'str': 2331} |
| `kind` | {'str': 2331} |
| `memAvailableKb` | {'int': 2331} |
| `memTotalKb` | {'int': 2331} |
| `memoryTuning` | {'bool': 2331} |
| `otherPssKb` | {'int': 2331} |
| `processes` | {'int': 2331} |
| `pssFallbackProcesses` | {'int': 2331} |
| `pssShmemKb` | {'int': 2331} |
| `shmemKb` | {'int': 2331} |
| `systemdProcesses` | {'int': 2331} |
| `systemdPssKb` | {'int': 2331} |
| `tmpfsDevShmKb` | {'int': 2331} |
| `tmpfsOtherKb` | {'int': 2331} |
| `tmpfsRunKb` | {'int': 2331} |
| `tmpfsRunUserKb` | {'int': 2331} |
| `tmpfsTailnetKb` | {'int': 2331} |
| `tmpfsTotalUsedKb` | {'int': 2331} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2331} |
| `boundedLogPssKb` | {'int': 2331} |
| `boxNodeOtherPssKb` | {'int': 2331} |
| `boxSystemPssKb` | {'int': 2331} |
| `cookiePersistPssKb` | {'int': 2331} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2331} |
| `desktopOtherPssKb` | {'int': 2331} |
| `egressTunnelPssKb` | {'int': 2331} |
| `execDaemonPrimaryPssKb` | {'int': 2331} |
| `execDaemonWindowProcesses` | {'int': 2331} |
| `execDaemonWindowPssKb` | {'int': 2331} |
| `exitWatchPssKb` | {'int': 2331} |
| `kind` | {'str': 2331} |
| `memoryTuning` | {'bool': 2331} |
| `memoryWatchPssKb` | {'int': 2331} |
| `picomPssKb` | {'int': 2331} |
| `playwrightServerPssKb` | {'int': 2331} |
| `playwrightWorkerPssKb` | {'int': 2331} |
| `sandHostPssKb` | {'int': 2331} |
| `sessionSyncPssKb` | {'int': 2331} |
| `storeFusePssKb` | {'int': 2331} |
| `supervisorPssKb` | {'int': 2331} |
| `systemdJournaldPssKb` | {'int': 2331} |
| `systemdOtherPssKb` | {'int': 2331} |
| `trustAnchorsPssKb` | {'int': 2331} |
| `uaGovernorPssKb` | {'int': 2331} |
| `unrecognizedNodeProcesses` | {'int': 2331} |
| `unrecognizedNodePssKb` | {'int': 2331} |
| `unrecognizedOtherPssKb` | {'int': 2331} |
| `webBotAuthPssKb` | {'int': 2331} |
| `websockifyPssKb` | {'int': 2331} |
| `windowRouterPssKb` | {'int': 2331} |
| `x11vncPssKb` | {'int': 2331} |
| `xfcePanelPssKb` | {'int': 2331} |
| `xfwm4PssKb` | {'int': 2331} |
| `xvfbPssKb` | {'int': 2331} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 459} |
| `kind` | {'str': 459} |
| `source` | {'str': 459} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2331 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
