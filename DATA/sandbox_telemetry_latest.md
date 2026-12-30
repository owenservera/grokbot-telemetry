# sandbox_telemetry_parse — 2026-12-30 13:21:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3153918 lines=4476
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2036 |
| `process_role_sample` | 2036 |
| `store_fuse_start` | 396 |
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
| `chromeBrowserPssKb` | {'int': 2036} |
| `chromeGpuPssKb` | {'int': 2036} |
| `chromeOtherPssKb` | {'int': 2036} |
| `chromeProcesses` | {'int': 2036} |
| `chromeProfiles` | {'int': 2036} |
| `chromeRendererMaxPssKb` | {'int': 2036} |
| `chromeRendererPssKb` | {'int': 2036} |
| `chromeRenderers` | {'int': 2036} |
| `chromeTabs` | {'int': 2036} |
| `chromeTabsProbedProfiles` | {'int': 2036} |
| `chromeUtilityPssKb` | {'int': 2036} |
| `desktopPssKb` | {'int': 2036} |
| `hostPssKb` | {'int': 2036} |
| `initMode` | {'str': 2036} |
| `kind` | {'str': 2036} |
| `memAvailableKb` | {'int': 2036} |
| `memTotalKb` | {'int': 2036} |
| `memoryTuning` | {'bool': 2036} |
| `otherPssKb` | {'int': 2036} |
| `processes` | {'int': 2036} |
| `pssFallbackProcesses` | {'int': 2036} |
| `pssShmemKb` | {'int': 2036} |
| `shmemKb` | {'int': 2036} |
| `systemdProcesses` | {'int': 2036} |
| `systemdPssKb` | {'int': 2036} |
| `tmpfsDevShmKb` | {'int': 2036} |
| `tmpfsOtherKb` | {'int': 2036} |
| `tmpfsRunKb` | {'int': 2036} |
| `tmpfsRunUserKb` | {'int': 2036} |
| `tmpfsTailnetKb` | {'int': 2036} |
| `tmpfsTotalUsedKb` | {'int': 2036} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2036} |
| `boundedLogPssKb` | {'int': 2036} |
| `boxNodeOtherPssKb` | {'int': 2036} |
| `boxSystemPssKb` | {'int': 2036} |
| `cookiePersistPssKb` | {'int': 2036} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2036} |
| `desktopOtherPssKb` | {'int': 2036} |
| `egressTunnelPssKb` | {'int': 2036} |
| `execDaemonPrimaryPssKb` | {'int': 2036} |
| `execDaemonWindowProcesses` | {'int': 2036} |
| `execDaemonWindowPssKb` | {'int': 2036} |
| `exitWatchPssKb` | {'int': 2036} |
| `kind` | {'str': 2036} |
| `memoryTuning` | {'bool': 2036} |
| `memoryWatchPssKb` | {'int': 2036} |
| `picomPssKb` | {'int': 2036} |
| `playwrightServerPssKb` | {'int': 2036} |
| `playwrightWorkerPssKb` | {'int': 2036} |
| `sandHostPssKb` | {'int': 2036} |
| `sessionSyncPssKb` | {'int': 2036} |
| `storeFusePssKb` | {'int': 2036} |
| `supervisorPssKb` | {'int': 2036} |
| `systemdJournaldPssKb` | {'int': 2036} |
| `systemdOtherPssKb` | {'int': 2036} |
| `trustAnchorsPssKb` | {'int': 2036} |
| `uaGovernorPssKb` | {'int': 2036} |
| `unrecognizedNodeProcesses` | {'int': 2036} |
| `unrecognizedNodePssKb` | {'int': 2036} |
| `unrecognizedOtherPssKb` | {'int': 2036} |
| `webBotAuthPssKb` | {'int': 2036} |
| `websockifyPssKb` | {'int': 2036} |
| `windowRouterPssKb` | {'int': 2036} |
| `x11vncPssKb` | {'int': 2036} |
| `xfcePanelPssKb` | {'int': 2036} |
| `xfwm4PssKb` | {'int': 2036} |
| `xvfbPssKb` | {'int': 2036} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 396} |
| `kind` | {'str': 396} |
| `source` | {'str': 396} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2036 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
