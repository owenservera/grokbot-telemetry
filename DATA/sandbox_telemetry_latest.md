# sandbox_telemetry_parse — 2026-12-30 15:03:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3260874 lines=4628
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2105 |
| `process_role_sample` | 2105 |
| `store_fuse_start` | 410 |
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
| `chromeBrowserPssKb` | {'int': 2105} |
| `chromeGpuPssKb` | {'int': 2105} |
| `chromeOtherPssKb` | {'int': 2105} |
| `chromeProcesses` | {'int': 2105} |
| `chromeProfiles` | {'int': 2105} |
| `chromeRendererMaxPssKb` | {'int': 2105} |
| `chromeRendererPssKb` | {'int': 2105} |
| `chromeRenderers` | {'int': 2105} |
| `chromeTabs` | {'int': 2105} |
| `chromeTabsProbedProfiles` | {'int': 2105} |
| `chromeUtilityPssKb` | {'int': 2105} |
| `desktopPssKb` | {'int': 2105} |
| `hostPssKb` | {'int': 2105} |
| `initMode` | {'str': 2105} |
| `kind` | {'str': 2105} |
| `memAvailableKb` | {'int': 2105} |
| `memTotalKb` | {'int': 2105} |
| `memoryTuning` | {'bool': 2105} |
| `otherPssKb` | {'int': 2105} |
| `processes` | {'int': 2105} |
| `pssFallbackProcesses` | {'int': 2105} |
| `pssShmemKb` | {'int': 2105} |
| `shmemKb` | {'int': 2105} |
| `systemdProcesses` | {'int': 2105} |
| `systemdPssKb` | {'int': 2105} |
| `tmpfsDevShmKb` | {'int': 2105} |
| `tmpfsOtherKb` | {'int': 2105} |
| `tmpfsRunKb` | {'int': 2105} |
| `tmpfsRunUserKb` | {'int': 2105} |
| `tmpfsTailnetKb` | {'int': 2105} |
| `tmpfsTotalUsedKb` | {'int': 2105} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2105} |
| `boundedLogPssKb` | {'int': 2105} |
| `boxNodeOtherPssKb` | {'int': 2105} |
| `boxSystemPssKb` | {'int': 2105} |
| `cookiePersistPssKb` | {'int': 2105} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2105} |
| `desktopOtherPssKb` | {'int': 2105} |
| `egressTunnelPssKb` | {'int': 2105} |
| `execDaemonPrimaryPssKb` | {'int': 2105} |
| `execDaemonWindowProcesses` | {'int': 2105} |
| `execDaemonWindowPssKb` | {'int': 2105} |
| `exitWatchPssKb` | {'int': 2105} |
| `kind` | {'str': 2105} |
| `memoryTuning` | {'bool': 2105} |
| `memoryWatchPssKb` | {'int': 2105} |
| `picomPssKb` | {'int': 2105} |
| `playwrightServerPssKb` | {'int': 2105} |
| `playwrightWorkerPssKb` | {'int': 2105} |
| `sandHostPssKb` | {'int': 2105} |
| `sessionSyncPssKb` | {'int': 2105} |
| `storeFusePssKb` | {'int': 2105} |
| `supervisorPssKb` | {'int': 2105} |
| `systemdJournaldPssKb` | {'int': 2105} |
| `systemdOtherPssKb` | {'int': 2105} |
| `trustAnchorsPssKb` | {'int': 2105} |
| `uaGovernorPssKb` | {'int': 2105} |
| `unrecognizedNodeProcesses` | {'int': 2105} |
| `unrecognizedNodePssKb` | {'int': 2105} |
| `unrecognizedOtherPssKb` | {'int': 2105} |
| `webBotAuthPssKb` | {'int': 2105} |
| `websockifyPssKb` | {'int': 2105} |
| `windowRouterPssKb` | {'int': 2105} |
| `x11vncPssKb` | {'int': 2105} |
| `xfcePanelPssKb` | {'int': 2105} |
| `xfwm4PssKb` | {'int': 2105} |
| `xvfbPssKb` | {'int': 2105} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 410} |
| `kind` | {'str': 410} |
| `source` | {'str': 410} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2105 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
