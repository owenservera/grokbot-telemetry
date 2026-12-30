# sandbox_telemetry_parse — 2026-12-30 06:11:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2681232 lines=3803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1731 |
| `process_role_sample` | 1731 |
| `store_fuse_start` | 333 |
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
| `chromeBrowserPssKb` | {'int': 1731} |
| `chromeGpuPssKb` | {'int': 1731} |
| `chromeOtherPssKb` | {'int': 1731} |
| `chromeProcesses` | {'int': 1731} |
| `chromeProfiles` | {'int': 1731} |
| `chromeRendererMaxPssKb` | {'int': 1731} |
| `chromeRendererPssKb` | {'int': 1731} |
| `chromeRenderers` | {'int': 1731} |
| `chromeTabs` | {'int': 1731} |
| `chromeTabsProbedProfiles` | {'int': 1731} |
| `chromeUtilityPssKb` | {'int': 1731} |
| `desktopPssKb` | {'int': 1731} |
| `hostPssKb` | {'int': 1731} |
| `initMode` | {'str': 1731} |
| `kind` | {'str': 1731} |
| `memAvailableKb` | {'int': 1731} |
| `memTotalKb` | {'int': 1731} |
| `memoryTuning` | {'bool': 1731} |
| `otherPssKb` | {'int': 1731} |
| `processes` | {'int': 1731} |
| `pssFallbackProcesses` | {'int': 1731} |
| `pssShmemKb` | {'int': 1731} |
| `shmemKb` | {'int': 1731} |
| `systemdProcesses` | {'int': 1731} |
| `systemdPssKb` | {'int': 1731} |
| `tmpfsDevShmKb` | {'int': 1731} |
| `tmpfsOtherKb` | {'int': 1731} |
| `tmpfsRunKb` | {'int': 1731} |
| `tmpfsRunUserKb` | {'int': 1731} |
| `tmpfsTailnetKb` | {'int': 1731} |
| `tmpfsTotalUsedKb` | {'int': 1731} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1731} |
| `boundedLogPssKb` | {'int': 1731} |
| `boxNodeOtherPssKb` | {'int': 1731} |
| `boxSystemPssKb` | {'int': 1731} |
| `cookiePersistPssKb` | {'int': 1731} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1731} |
| `desktopOtherPssKb` | {'int': 1731} |
| `egressTunnelPssKb` | {'int': 1731} |
| `execDaemonPrimaryPssKb` | {'int': 1731} |
| `execDaemonWindowProcesses` | {'int': 1731} |
| `execDaemonWindowPssKb` | {'int': 1731} |
| `exitWatchPssKb` | {'int': 1731} |
| `kind` | {'str': 1731} |
| `memoryTuning` | {'bool': 1731} |
| `memoryWatchPssKb` | {'int': 1731} |
| `picomPssKb` | {'int': 1731} |
| `playwrightServerPssKb` | {'int': 1731} |
| `playwrightWorkerPssKb` | {'int': 1731} |
| `sandHostPssKb` | {'int': 1731} |
| `sessionSyncPssKb` | {'int': 1731} |
| `storeFusePssKb` | {'int': 1731} |
| `supervisorPssKb` | {'int': 1731} |
| `systemdJournaldPssKb` | {'int': 1731} |
| `systemdOtherPssKb` | {'int': 1731} |
| `trustAnchorsPssKb` | {'int': 1731} |
| `uaGovernorPssKb` | {'int': 1731} |
| `unrecognizedNodeProcesses` | {'int': 1731} |
| `unrecognizedNodePssKb` | {'int': 1731} |
| `unrecognizedOtherPssKb` | {'int': 1731} |
| `webBotAuthPssKb` | {'int': 1731} |
| `websockifyPssKb` | {'int': 1731} |
| `windowRouterPssKb` | {'int': 1731} |
| `x11vncPssKb` | {'int': 1731} |
| `xfcePanelPssKb` | {'int': 1731} |
| `xfwm4PssKb` | {'int': 1731} |
| `xvfbPssKb` | {'int': 1731} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1731 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
