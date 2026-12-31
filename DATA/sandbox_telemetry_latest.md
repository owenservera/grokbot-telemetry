# sandbox_telemetry_parse — 2026-12-31 16:51:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4937480 lines=7032
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3186 |
| `process_role_sample` | 3186 |
| `store_fuse_start` | 648 |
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
| `chromeBrowserPssKb` | {'int': 3186} |
| `chromeGpuPssKb` | {'int': 3186} |
| `chromeOtherPssKb` | {'int': 3186} |
| `chromeProcesses` | {'int': 3186} |
| `chromeProfiles` | {'int': 3186} |
| `chromeRendererMaxPssKb` | {'int': 3186} |
| `chromeRendererPssKb` | {'int': 3186} |
| `chromeRenderers` | {'int': 3186} |
| `chromeTabs` | {'int': 3186} |
| `chromeTabsProbedProfiles` | {'int': 3186} |
| `chromeUtilityPssKb` | {'int': 3186} |
| `desktopPssKb` | {'int': 3186} |
| `hostPssKb` | {'int': 3186} |
| `initMode` | {'str': 3186} |
| `kind` | {'str': 3186} |
| `memAvailableKb` | {'int': 3186} |
| `memTotalKb` | {'int': 3186} |
| `memoryTuning` | {'bool': 3186} |
| `otherPssKb` | {'int': 3186} |
| `processes` | {'int': 3186} |
| `pssFallbackProcesses` | {'int': 3186} |
| `pssShmemKb` | {'int': 3186} |
| `shmemKb` | {'int': 3186} |
| `systemdProcesses` | {'int': 3186} |
| `systemdPssKb` | {'int': 3186} |
| `tmpfsDevShmKb` | {'int': 3186} |
| `tmpfsOtherKb` | {'int': 3186} |
| `tmpfsRunKb` | {'int': 3186} |
| `tmpfsRunUserKb` | {'int': 3186} |
| `tmpfsTailnetKb` | {'int': 3186} |
| `tmpfsTotalUsedKb` | {'int': 3186} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3186} |
| `boundedLogPssKb` | {'int': 3186} |
| `boxNodeOtherPssKb` | {'int': 3186} |
| `boxSystemPssKb` | {'int': 3186} |
| `cookiePersistPssKb` | {'int': 3186} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3186} |
| `desktopOtherPssKb` | {'int': 3186} |
| `egressTunnelPssKb` | {'int': 3186} |
| `execDaemonPrimaryPssKb` | {'int': 3186} |
| `execDaemonWindowProcesses` | {'int': 3186} |
| `execDaemonWindowPssKb` | {'int': 3186} |
| `exitWatchPssKb` | {'int': 3186} |
| `kind` | {'str': 3186} |
| `memoryTuning` | {'bool': 3186} |
| `memoryWatchPssKb` | {'int': 3186} |
| `picomPssKb` | {'int': 3186} |
| `playwrightServerPssKb` | {'int': 3186} |
| `playwrightWorkerPssKb` | {'int': 3186} |
| `sandHostPssKb` | {'int': 3186} |
| `sessionSyncPssKb` | {'int': 3186} |
| `storeFusePssKb` | {'int': 3186} |
| `supervisorPssKb` | {'int': 3186} |
| `systemdJournaldPssKb` | {'int': 3186} |
| `systemdOtherPssKb` | {'int': 3186} |
| `trustAnchorsPssKb` | {'int': 3186} |
| `uaGovernorPssKb` | {'int': 3186} |
| `unrecognizedNodeProcesses` | {'int': 3186} |
| `unrecognizedNodePssKb` | {'int': 3186} |
| `unrecognizedOtherPssKb` | {'int': 3186} |
| `webBotAuthPssKb` | {'int': 3186} |
| `websockifyPssKb` | {'int': 3186} |
| `windowRouterPssKb` | {'int': 3186} |
| `x11vncPssKb` | {'int': 3186} |
| `xfcePanelPssKb` | {'int': 3186} |
| `xfwm4PssKb` | {'int': 3186} |
| `xvfbPssKb` | {'int': 3186} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 648} |
| `kind` | {'str': 648} |
| `source` | {'str': 648} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3186 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
