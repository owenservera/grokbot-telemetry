# sandbox_telemetry_parse — 2026-12-29 08:18:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1206318 lines=1723
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 778 |
| `process_role_sample` | 778 |
| `store_fuse_start` | 159 |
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
| `chromeBrowserPssKb` | {'int': 778} |
| `chromeGpuPssKb` | {'int': 778} |
| `chromeOtherPssKb` | {'int': 778} |
| `chromeProcesses` | {'int': 778} |
| `chromeProfiles` | {'int': 778} |
| `chromeRendererMaxPssKb` | {'int': 778} |
| `chromeRendererPssKb` | {'int': 778} |
| `chromeRenderers` | {'int': 778} |
| `chromeTabs` | {'int': 778} |
| `chromeTabsProbedProfiles` | {'int': 778} |
| `chromeUtilityPssKb` | {'int': 778} |
| `desktopPssKb` | {'int': 778} |
| `hostPssKb` | {'int': 778} |
| `initMode` | {'str': 778} |
| `kind` | {'str': 778} |
| `memAvailableKb` | {'int': 778} |
| `memTotalKb` | {'int': 778} |
| `memoryTuning` | {'bool': 778} |
| `otherPssKb` | {'int': 778} |
| `processes` | {'int': 778} |
| `pssFallbackProcesses` | {'int': 778} |
| `pssShmemKb` | {'int': 778} |
| `shmemKb` | {'int': 778} |
| `systemdProcesses` | {'int': 778} |
| `systemdPssKb` | {'int': 778} |
| `tmpfsDevShmKb` | {'int': 778} |
| `tmpfsOtherKb` | {'int': 778} |
| `tmpfsRunKb` | {'int': 778} |
| `tmpfsRunUserKb` | {'int': 778} |
| `tmpfsTailnetKb` | {'int': 778} |
| `tmpfsTotalUsedKb` | {'int': 778} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 778} |
| `boundedLogPssKb` | {'int': 778} |
| `boxNodeOtherPssKb` | {'int': 778} |
| `boxSystemPssKb` | {'int': 778} |
| `cookiePersistPssKb` | {'int': 778} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 778} |
| `desktopOtherPssKb` | {'int': 778} |
| `egressTunnelPssKb` | {'int': 778} |
| `execDaemonPrimaryPssKb` | {'int': 778} |
| `execDaemonWindowProcesses` | {'int': 778} |
| `execDaemonWindowPssKb` | {'int': 778} |
| `exitWatchPssKb` | {'int': 778} |
| `kind` | {'str': 778} |
| `memoryTuning` | {'bool': 778} |
| `memoryWatchPssKb` | {'int': 778} |
| `picomPssKb` | {'int': 778} |
| `playwrightServerPssKb` | {'int': 778} |
| `playwrightWorkerPssKb` | {'int': 778} |
| `sandHostPssKb` | {'int': 778} |
| `sessionSyncPssKb` | {'int': 778} |
| `storeFusePssKb` | {'int': 778} |
| `supervisorPssKb` | {'int': 778} |
| `systemdJournaldPssKb` | {'int': 778} |
| `systemdOtherPssKb` | {'int': 778} |
| `trustAnchorsPssKb` | {'int': 778} |
| `uaGovernorPssKb` | {'int': 778} |
| `unrecognizedNodeProcesses` | {'int': 778} |
| `unrecognizedNodePssKb` | {'int': 778} |
| `unrecognizedOtherPssKb` | {'int': 778} |
| `webBotAuthPssKb` | {'int': 778} |
| `websockifyPssKb` | {'int': 778} |
| `windowRouterPssKb` | {'int': 778} |
| `x11vncPssKb` | {'int': 778} |
| `xfcePanelPssKb` | {'int': 778} |
| `xfwm4PssKb` | {'int': 778} |
| `xvfbPssKb` | {'int': 778} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 159} |
| `kind` | {'str': 159} |
| `source` | {'str': 159} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=778 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
