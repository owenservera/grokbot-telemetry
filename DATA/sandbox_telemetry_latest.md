# sandbox_telemetry_parse — 2026-12-30 16:24:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3346375 lines=4753
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2160 |
| `process_role_sample` | 2160 |
| `store_fuse_start` | 425 |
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
| `chromeBrowserPssKb` | {'int': 2160} |
| `chromeGpuPssKb` | {'int': 2160} |
| `chromeOtherPssKb` | {'int': 2160} |
| `chromeProcesses` | {'int': 2160} |
| `chromeProfiles` | {'int': 2160} |
| `chromeRendererMaxPssKb` | {'int': 2160} |
| `chromeRendererPssKb` | {'int': 2160} |
| `chromeRenderers` | {'int': 2160} |
| `chromeTabs` | {'int': 2160} |
| `chromeTabsProbedProfiles` | {'int': 2160} |
| `chromeUtilityPssKb` | {'int': 2160} |
| `desktopPssKb` | {'int': 2160} |
| `hostPssKb` | {'int': 2160} |
| `initMode` | {'str': 2160} |
| `kind` | {'str': 2160} |
| `memAvailableKb` | {'int': 2160} |
| `memTotalKb` | {'int': 2160} |
| `memoryTuning` | {'bool': 2160} |
| `otherPssKb` | {'int': 2160} |
| `processes` | {'int': 2160} |
| `pssFallbackProcesses` | {'int': 2160} |
| `pssShmemKb` | {'int': 2160} |
| `shmemKb` | {'int': 2160} |
| `systemdProcesses` | {'int': 2160} |
| `systemdPssKb` | {'int': 2160} |
| `tmpfsDevShmKb` | {'int': 2160} |
| `tmpfsOtherKb` | {'int': 2160} |
| `tmpfsRunKb` | {'int': 2160} |
| `tmpfsRunUserKb` | {'int': 2160} |
| `tmpfsTailnetKb` | {'int': 2160} |
| `tmpfsTotalUsedKb` | {'int': 2160} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2160} |
| `boundedLogPssKb` | {'int': 2160} |
| `boxNodeOtherPssKb` | {'int': 2160} |
| `boxSystemPssKb` | {'int': 2160} |
| `cookiePersistPssKb` | {'int': 2160} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2160} |
| `desktopOtherPssKb` | {'int': 2160} |
| `egressTunnelPssKb` | {'int': 2160} |
| `execDaemonPrimaryPssKb` | {'int': 2160} |
| `execDaemonWindowProcesses` | {'int': 2160} |
| `execDaemonWindowPssKb` | {'int': 2160} |
| `exitWatchPssKb` | {'int': 2160} |
| `kind` | {'str': 2160} |
| `memoryTuning` | {'bool': 2160} |
| `memoryWatchPssKb` | {'int': 2160} |
| `picomPssKb` | {'int': 2160} |
| `playwrightServerPssKb` | {'int': 2160} |
| `playwrightWorkerPssKb` | {'int': 2160} |
| `sandHostPssKb` | {'int': 2160} |
| `sessionSyncPssKb` | {'int': 2160} |
| `storeFusePssKb` | {'int': 2160} |
| `supervisorPssKb` | {'int': 2160} |
| `systemdJournaldPssKb` | {'int': 2160} |
| `systemdOtherPssKb` | {'int': 2160} |
| `trustAnchorsPssKb` | {'int': 2160} |
| `uaGovernorPssKb` | {'int': 2160} |
| `unrecognizedNodeProcesses` | {'int': 2160} |
| `unrecognizedNodePssKb` | {'int': 2160} |
| `unrecognizedOtherPssKb` | {'int': 2160} |
| `webBotAuthPssKb` | {'int': 2160} |
| `websockifyPssKb` | {'int': 2160} |
| `windowRouterPssKb` | {'int': 2160} |
| `x11vncPssKb` | {'int': 2160} |
| `xfcePanelPssKb` | {'int': 2160} |
| `xfwm4PssKb` | {'int': 2160} |
| `xvfbPssKb` | {'int': 2160} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 425} |
| `kind` | {'str': 425} |
| `source` | {'str': 425} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2160 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
