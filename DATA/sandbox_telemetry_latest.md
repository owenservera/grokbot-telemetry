# sandbox_telemetry_parse — 2026-12-30 08:18:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2825254 lines=4007
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1824 |
| `process_role_sample` | 1824 |
| `store_fuse_start` | 351 |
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
| `chromeBrowserPssKb` | {'int': 1824} |
| `chromeGpuPssKb` | {'int': 1824} |
| `chromeOtherPssKb` | {'int': 1824} |
| `chromeProcesses` | {'int': 1824} |
| `chromeProfiles` | {'int': 1824} |
| `chromeRendererMaxPssKb` | {'int': 1824} |
| `chromeRendererPssKb` | {'int': 1824} |
| `chromeRenderers` | {'int': 1824} |
| `chromeTabs` | {'int': 1824} |
| `chromeTabsProbedProfiles` | {'int': 1824} |
| `chromeUtilityPssKb` | {'int': 1824} |
| `desktopPssKb` | {'int': 1824} |
| `hostPssKb` | {'int': 1824} |
| `initMode` | {'str': 1824} |
| `kind` | {'str': 1824} |
| `memAvailableKb` | {'int': 1824} |
| `memTotalKb` | {'int': 1824} |
| `memoryTuning` | {'bool': 1824} |
| `otherPssKb` | {'int': 1824} |
| `processes` | {'int': 1824} |
| `pssFallbackProcesses` | {'int': 1824} |
| `pssShmemKb` | {'int': 1824} |
| `shmemKb` | {'int': 1824} |
| `systemdProcesses` | {'int': 1824} |
| `systemdPssKb` | {'int': 1824} |
| `tmpfsDevShmKb` | {'int': 1824} |
| `tmpfsOtherKb` | {'int': 1824} |
| `tmpfsRunKb` | {'int': 1824} |
| `tmpfsRunUserKb` | {'int': 1824} |
| `tmpfsTailnetKb` | {'int': 1824} |
| `tmpfsTotalUsedKb` | {'int': 1824} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1824} |
| `boundedLogPssKb` | {'int': 1824} |
| `boxNodeOtherPssKb` | {'int': 1824} |
| `boxSystemPssKb` | {'int': 1824} |
| `cookiePersistPssKb` | {'int': 1824} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1824} |
| `desktopOtherPssKb` | {'int': 1824} |
| `egressTunnelPssKb` | {'int': 1824} |
| `execDaemonPrimaryPssKb` | {'int': 1824} |
| `execDaemonWindowProcesses` | {'int': 1824} |
| `execDaemonWindowPssKb` | {'int': 1824} |
| `exitWatchPssKb` | {'int': 1824} |
| `kind` | {'str': 1824} |
| `memoryTuning` | {'bool': 1824} |
| `memoryWatchPssKb` | {'int': 1824} |
| `picomPssKb` | {'int': 1824} |
| `playwrightServerPssKb` | {'int': 1824} |
| `playwrightWorkerPssKb` | {'int': 1824} |
| `sandHostPssKb` | {'int': 1824} |
| `sessionSyncPssKb` | {'int': 1824} |
| `storeFusePssKb` | {'int': 1824} |
| `supervisorPssKb` | {'int': 1824} |
| `systemdJournaldPssKb` | {'int': 1824} |
| `systemdOtherPssKb` | {'int': 1824} |
| `trustAnchorsPssKb` | {'int': 1824} |
| `uaGovernorPssKb` | {'int': 1824} |
| `unrecognizedNodeProcesses` | {'int': 1824} |
| `unrecognizedNodePssKb` | {'int': 1824} |
| `unrecognizedOtherPssKb` | {'int': 1824} |
| `webBotAuthPssKb` | {'int': 1824} |
| `websockifyPssKb` | {'int': 1824} |
| `windowRouterPssKb` | {'int': 1824} |
| `x11vncPssKb` | {'int': 1824} |
| `xfcePanelPssKb` | {'int': 1824} |
| `xfwm4PssKb` | {'int': 1824} |
| `xvfbPssKb` | {'int': 1824} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 351} |
| `kind` | {'str': 351} |
| `source` | {'str': 351} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1824 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
