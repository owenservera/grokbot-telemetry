# sandbox_telemetry_parse — 2026-12-30 05:18:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2604424 lines=3701
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1681 |
| `process_role_sample` | 1681 |
| `store_fuse_start` | 331 |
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
| `chromeBrowserPssKb` | {'int': 1681} |
| `chromeGpuPssKb` | {'int': 1681} |
| `chromeOtherPssKb` | {'int': 1681} |
| `chromeProcesses` | {'int': 1681} |
| `chromeProfiles` | {'int': 1681} |
| `chromeRendererMaxPssKb` | {'int': 1681} |
| `chromeRendererPssKb` | {'int': 1681} |
| `chromeRenderers` | {'int': 1681} |
| `chromeTabs` | {'int': 1681} |
| `chromeTabsProbedProfiles` | {'int': 1681} |
| `chromeUtilityPssKb` | {'int': 1681} |
| `desktopPssKb` | {'int': 1681} |
| `hostPssKb` | {'int': 1681} |
| `initMode` | {'str': 1681} |
| `kind` | {'str': 1681} |
| `memAvailableKb` | {'int': 1681} |
| `memTotalKb` | {'int': 1681} |
| `memoryTuning` | {'bool': 1681} |
| `otherPssKb` | {'int': 1681} |
| `processes` | {'int': 1681} |
| `pssFallbackProcesses` | {'int': 1681} |
| `pssShmemKb` | {'int': 1681} |
| `shmemKb` | {'int': 1681} |
| `systemdProcesses` | {'int': 1681} |
| `systemdPssKb` | {'int': 1681} |
| `tmpfsDevShmKb` | {'int': 1681} |
| `tmpfsOtherKb` | {'int': 1681} |
| `tmpfsRunKb` | {'int': 1681} |
| `tmpfsRunUserKb` | {'int': 1681} |
| `tmpfsTailnetKb` | {'int': 1681} |
| `tmpfsTotalUsedKb` | {'int': 1681} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1681} |
| `boundedLogPssKb` | {'int': 1681} |
| `boxNodeOtherPssKb` | {'int': 1681} |
| `boxSystemPssKb` | {'int': 1681} |
| `cookiePersistPssKb` | {'int': 1681} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1681} |
| `desktopOtherPssKb` | {'int': 1681} |
| `egressTunnelPssKb` | {'int': 1681} |
| `execDaemonPrimaryPssKb` | {'int': 1681} |
| `execDaemonWindowProcesses` | {'int': 1681} |
| `execDaemonWindowPssKb` | {'int': 1681} |
| `exitWatchPssKb` | {'int': 1681} |
| `kind` | {'str': 1681} |
| `memoryTuning` | {'bool': 1681} |
| `memoryWatchPssKb` | {'int': 1681} |
| `picomPssKb` | {'int': 1681} |
| `playwrightServerPssKb` | {'int': 1681} |
| `playwrightWorkerPssKb` | {'int': 1681} |
| `sandHostPssKb` | {'int': 1681} |
| `sessionSyncPssKb` | {'int': 1681} |
| `storeFusePssKb` | {'int': 1681} |
| `supervisorPssKb` | {'int': 1681} |
| `systemdJournaldPssKb` | {'int': 1681} |
| `systemdOtherPssKb` | {'int': 1681} |
| `trustAnchorsPssKb` | {'int': 1681} |
| `uaGovernorPssKb` | {'int': 1681} |
| `unrecognizedNodeProcesses` | {'int': 1681} |
| `unrecognizedNodePssKb` | {'int': 1681} |
| `unrecognizedOtherPssKb` | {'int': 1681} |
| `webBotAuthPssKb` | {'int': 1681} |
| `websockifyPssKb` | {'int': 1681} |
| `windowRouterPssKb` | {'int': 1681} |
| `x11vncPssKb` | {'int': 1681} |
| `xfcePanelPssKb` | {'int': 1681} |
| `xfwm4PssKb` | {'int': 1681} |
| `xvfbPssKb` | {'int': 1681} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 331} |
| `kind` | {'str': 331} |
| `source` | {'str': 331} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1681 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
