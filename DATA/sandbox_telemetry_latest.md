# sandbox_telemetry_parse — 2026-12-28 17:54:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=246820 lines=356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 159 |
| `process_role_sample` | 159 |
| `store_fuse_start` | 30 |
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
| `chromeBrowserPssKb` | {'int': 159} |
| `chromeGpuPssKb` | {'int': 159} |
| `chromeOtherPssKb` | {'int': 159} |
| `chromeProcesses` | {'int': 159} |
| `chromeProfiles` | {'int': 159} |
| `chromeRendererMaxPssKb` | {'int': 159} |
| `chromeRendererPssKb` | {'int': 159} |
| `chromeRenderers` | {'int': 159} |
| `chromeTabs` | {'int': 159} |
| `chromeTabsProbedProfiles` | {'int': 159} |
| `chromeUtilityPssKb` | {'int': 159} |
| `desktopPssKb` | {'int': 159} |
| `hostPssKb` | {'int': 159} |
| `initMode` | {'str': 159} |
| `kind` | {'str': 159} |
| `memAvailableKb` | {'int': 159} |
| `memTotalKb` | {'int': 159} |
| `memoryTuning` | {'bool': 159} |
| `otherPssKb` | {'int': 159} |
| `processes` | {'int': 159} |
| `pssFallbackProcesses` | {'int': 159} |
| `pssShmemKb` | {'int': 159} |
| `shmemKb` | {'int': 159} |
| `systemdProcesses` | {'int': 159} |
| `systemdPssKb` | {'int': 159} |
| `tmpfsDevShmKb` | {'int': 159} |
| `tmpfsOtherKb` | {'int': 159} |
| `tmpfsRunKb` | {'int': 159} |
| `tmpfsRunUserKb` | {'int': 159} |
| `tmpfsTailnetKb` | {'int': 159} |
| `tmpfsTotalUsedKb` | {'int': 159} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 159} |
| `boundedLogPssKb` | {'int': 159} |
| `boxNodeOtherPssKb` | {'int': 159} |
| `boxSystemPssKb` | {'int': 159} |
| `cookiePersistPssKb` | {'int': 159} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 159} |
| `desktopOtherPssKb` | {'int': 159} |
| `egressTunnelPssKb` | {'int': 159} |
| `execDaemonPrimaryPssKb` | {'int': 159} |
| `execDaemonWindowProcesses` | {'int': 159} |
| `execDaemonWindowPssKb` | {'int': 159} |
| `exitWatchPssKb` | {'int': 159} |
| `kind` | {'str': 159} |
| `memoryTuning` | {'bool': 159} |
| `memoryWatchPssKb` | {'int': 159} |
| `picomPssKb` | {'int': 159} |
| `playwrightServerPssKb` | {'int': 159} |
| `playwrightWorkerPssKb` | {'int': 159} |
| `sandHostPssKb` | {'int': 159} |
| `sessionSyncPssKb` | {'int': 159} |
| `storeFusePssKb` | {'int': 159} |
| `supervisorPssKb` | {'int': 159} |
| `systemdJournaldPssKb` | {'int': 159} |
| `systemdOtherPssKb` | {'int': 159} |
| `trustAnchorsPssKb` | {'int': 159} |
| `uaGovernorPssKb` | {'int': 159} |
| `unrecognizedNodeProcesses` | {'int': 159} |
| `unrecognizedNodePssKb` | {'int': 159} |
| `unrecognizedOtherPssKb` | {'int': 159} |
| `webBotAuthPssKb` | {'int': 159} |
| `websockifyPssKb` | {'int': 159} |
| `windowRouterPssKb` | {'int': 159} |
| `x11vncPssKb` | {'int': 159} |
| `xfcePanelPssKb` | {'int': 159} |
| `xfwm4PssKb` | {'int': 159} |
| `xvfbPssKb` | {'int': 159} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 30} |
| `kind` | {'str': 30} |
| `source` | {'str': 30} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=159 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
