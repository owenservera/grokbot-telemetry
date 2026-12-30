# sandbox_telemetry_parse — 2026-12-30 08:10:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2818972 lines=3997
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1820 |
| `process_role_sample` | 1820 |
| `store_fuse_start` | 349 |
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
| `chromeBrowserPssKb` | {'int': 1820} |
| `chromeGpuPssKb` | {'int': 1820} |
| `chromeOtherPssKb` | {'int': 1820} |
| `chromeProcesses` | {'int': 1820} |
| `chromeProfiles` | {'int': 1820} |
| `chromeRendererMaxPssKb` | {'int': 1820} |
| `chromeRendererPssKb` | {'int': 1820} |
| `chromeRenderers` | {'int': 1820} |
| `chromeTabs` | {'int': 1820} |
| `chromeTabsProbedProfiles` | {'int': 1820} |
| `chromeUtilityPssKb` | {'int': 1820} |
| `desktopPssKb` | {'int': 1820} |
| `hostPssKb` | {'int': 1820} |
| `initMode` | {'str': 1820} |
| `kind` | {'str': 1820} |
| `memAvailableKb` | {'int': 1820} |
| `memTotalKb` | {'int': 1820} |
| `memoryTuning` | {'bool': 1820} |
| `otherPssKb` | {'int': 1820} |
| `processes` | {'int': 1820} |
| `pssFallbackProcesses` | {'int': 1820} |
| `pssShmemKb` | {'int': 1820} |
| `shmemKb` | {'int': 1820} |
| `systemdProcesses` | {'int': 1820} |
| `systemdPssKb` | {'int': 1820} |
| `tmpfsDevShmKb` | {'int': 1820} |
| `tmpfsOtherKb` | {'int': 1820} |
| `tmpfsRunKb` | {'int': 1820} |
| `tmpfsRunUserKb` | {'int': 1820} |
| `tmpfsTailnetKb` | {'int': 1820} |
| `tmpfsTotalUsedKb` | {'int': 1820} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1820} |
| `boundedLogPssKb` | {'int': 1820} |
| `boxNodeOtherPssKb` | {'int': 1820} |
| `boxSystemPssKb` | {'int': 1820} |
| `cookiePersistPssKb` | {'int': 1820} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1820} |
| `desktopOtherPssKb` | {'int': 1820} |
| `egressTunnelPssKb` | {'int': 1820} |
| `execDaemonPrimaryPssKb` | {'int': 1820} |
| `execDaemonWindowProcesses` | {'int': 1820} |
| `execDaemonWindowPssKb` | {'int': 1820} |
| `exitWatchPssKb` | {'int': 1820} |
| `kind` | {'str': 1820} |
| `memoryTuning` | {'bool': 1820} |
| `memoryWatchPssKb` | {'int': 1820} |
| `picomPssKb` | {'int': 1820} |
| `playwrightServerPssKb` | {'int': 1820} |
| `playwrightWorkerPssKb` | {'int': 1820} |
| `sandHostPssKb` | {'int': 1820} |
| `sessionSyncPssKb` | {'int': 1820} |
| `storeFusePssKb` | {'int': 1820} |
| `supervisorPssKb` | {'int': 1820} |
| `systemdJournaldPssKb` | {'int': 1820} |
| `systemdOtherPssKb` | {'int': 1820} |
| `trustAnchorsPssKb` | {'int': 1820} |
| `uaGovernorPssKb` | {'int': 1820} |
| `unrecognizedNodeProcesses` | {'int': 1820} |
| `unrecognizedNodePssKb` | {'int': 1820} |
| `unrecognizedOtherPssKb` | {'int': 1820} |
| `webBotAuthPssKb` | {'int': 1820} |
| `websockifyPssKb` | {'int': 1820} |
| `windowRouterPssKb` | {'int': 1820} |
| `x11vncPssKb` | {'int': 1820} |
| `xfcePanelPssKb` | {'int': 1820} |
| `xfwm4PssKb` | {'int': 1820} |
| `xvfbPssKb` | {'int': 1820} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 349} |
| `kind` | {'str': 349} |
| `source` | {'str': 349} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1820 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
