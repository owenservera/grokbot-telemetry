# sandbox_telemetry_parse — 2026-12-30 08:59:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2859479 lines=4057
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1846 |
| `process_role_sample` | 1846 |
| `store_fuse_start` | 357 |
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
| `chromeBrowserPssKb` | {'int': 1846} |
| `chromeGpuPssKb` | {'int': 1846} |
| `chromeOtherPssKb` | {'int': 1846} |
| `chromeProcesses` | {'int': 1846} |
| `chromeProfiles` | {'int': 1846} |
| `chromeRendererMaxPssKb` | {'int': 1846} |
| `chromeRendererPssKb` | {'int': 1846} |
| `chromeRenderers` | {'int': 1846} |
| `chromeTabs` | {'int': 1846} |
| `chromeTabsProbedProfiles` | {'int': 1846} |
| `chromeUtilityPssKb` | {'int': 1846} |
| `desktopPssKb` | {'int': 1846} |
| `hostPssKb` | {'int': 1846} |
| `initMode` | {'str': 1846} |
| `kind` | {'str': 1846} |
| `memAvailableKb` | {'int': 1846} |
| `memTotalKb` | {'int': 1846} |
| `memoryTuning` | {'bool': 1846} |
| `otherPssKb` | {'int': 1846} |
| `processes` | {'int': 1846} |
| `pssFallbackProcesses` | {'int': 1846} |
| `pssShmemKb` | {'int': 1846} |
| `shmemKb` | {'int': 1846} |
| `systemdProcesses` | {'int': 1846} |
| `systemdPssKb` | {'int': 1846} |
| `tmpfsDevShmKb` | {'int': 1846} |
| `tmpfsOtherKb` | {'int': 1846} |
| `tmpfsRunKb` | {'int': 1846} |
| `tmpfsRunUserKb` | {'int': 1846} |
| `tmpfsTailnetKb` | {'int': 1846} |
| `tmpfsTotalUsedKb` | {'int': 1846} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1846} |
| `boundedLogPssKb` | {'int': 1846} |
| `boxNodeOtherPssKb` | {'int': 1846} |
| `boxSystemPssKb` | {'int': 1846} |
| `cookiePersistPssKb` | {'int': 1846} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1846} |
| `desktopOtherPssKb` | {'int': 1846} |
| `egressTunnelPssKb` | {'int': 1846} |
| `execDaemonPrimaryPssKb` | {'int': 1846} |
| `execDaemonWindowProcesses` | {'int': 1846} |
| `execDaemonWindowPssKb` | {'int': 1846} |
| `exitWatchPssKb` | {'int': 1846} |
| `kind` | {'str': 1846} |
| `memoryTuning` | {'bool': 1846} |
| `memoryWatchPssKb` | {'int': 1846} |
| `picomPssKb` | {'int': 1846} |
| `playwrightServerPssKb` | {'int': 1846} |
| `playwrightWorkerPssKb` | {'int': 1846} |
| `sandHostPssKb` | {'int': 1846} |
| `sessionSyncPssKb` | {'int': 1846} |
| `storeFusePssKb` | {'int': 1846} |
| `supervisorPssKb` | {'int': 1846} |
| `systemdJournaldPssKb` | {'int': 1846} |
| `systemdOtherPssKb` | {'int': 1846} |
| `trustAnchorsPssKb` | {'int': 1846} |
| `uaGovernorPssKb` | {'int': 1846} |
| `unrecognizedNodeProcesses` | {'int': 1846} |
| `unrecognizedNodePssKb` | {'int': 1846} |
| `unrecognizedOtherPssKb` | {'int': 1846} |
| `webBotAuthPssKb` | {'int': 1846} |
| `websockifyPssKb` | {'int': 1846} |
| `windowRouterPssKb` | {'int': 1846} |
| `x11vncPssKb` | {'int': 1846} |
| `xfcePanelPssKb` | {'int': 1846} |
| `xfwm4PssKb` | {'int': 1846} |
| `xvfbPssKb` | {'int': 1846} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 357} |
| `kind` | {'str': 357} |
| `source` | {'str': 357} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1846 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
