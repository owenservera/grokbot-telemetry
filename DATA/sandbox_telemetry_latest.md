# sandbox_telemetry_parse — 2026-12-30 06:16:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2688897 lines=3813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1736 |
| `process_role_sample` | 1736 |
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
| `chromeBrowserPssKb` | {'int': 1736} |
| `chromeGpuPssKb` | {'int': 1736} |
| `chromeOtherPssKb` | {'int': 1736} |
| `chromeProcesses` | {'int': 1736} |
| `chromeProfiles` | {'int': 1736} |
| `chromeRendererMaxPssKb` | {'int': 1736} |
| `chromeRendererPssKb` | {'int': 1736} |
| `chromeRenderers` | {'int': 1736} |
| `chromeTabs` | {'int': 1736} |
| `chromeTabsProbedProfiles` | {'int': 1736} |
| `chromeUtilityPssKb` | {'int': 1736} |
| `desktopPssKb` | {'int': 1736} |
| `hostPssKb` | {'int': 1736} |
| `initMode` | {'str': 1736} |
| `kind` | {'str': 1736} |
| `memAvailableKb` | {'int': 1736} |
| `memTotalKb` | {'int': 1736} |
| `memoryTuning` | {'bool': 1736} |
| `otherPssKb` | {'int': 1736} |
| `processes` | {'int': 1736} |
| `pssFallbackProcesses` | {'int': 1736} |
| `pssShmemKb` | {'int': 1736} |
| `shmemKb` | {'int': 1736} |
| `systemdProcesses` | {'int': 1736} |
| `systemdPssKb` | {'int': 1736} |
| `tmpfsDevShmKb` | {'int': 1736} |
| `tmpfsOtherKb` | {'int': 1736} |
| `tmpfsRunKb` | {'int': 1736} |
| `tmpfsRunUserKb` | {'int': 1736} |
| `tmpfsTailnetKb` | {'int': 1736} |
| `tmpfsTotalUsedKb` | {'int': 1736} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1736} |
| `boundedLogPssKb` | {'int': 1736} |
| `boxNodeOtherPssKb` | {'int': 1736} |
| `boxSystemPssKb` | {'int': 1736} |
| `cookiePersistPssKb` | {'int': 1736} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1736} |
| `desktopOtherPssKb` | {'int': 1736} |
| `egressTunnelPssKb` | {'int': 1736} |
| `execDaemonPrimaryPssKb` | {'int': 1736} |
| `execDaemonWindowProcesses` | {'int': 1736} |
| `execDaemonWindowPssKb` | {'int': 1736} |
| `exitWatchPssKb` | {'int': 1736} |
| `kind` | {'str': 1736} |
| `memoryTuning` | {'bool': 1736} |
| `memoryWatchPssKb` | {'int': 1736} |
| `picomPssKb` | {'int': 1736} |
| `playwrightServerPssKb` | {'int': 1736} |
| `playwrightWorkerPssKb` | {'int': 1736} |
| `sandHostPssKb` | {'int': 1736} |
| `sessionSyncPssKb` | {'int': 1736} |
| `storeFusePssKb` | {'int': 1736} |
| `supervisorPssKb` | {'int': 1736} |
| `systemdJournaldPssKb` | {'int': 1736} |
| `systemdOtherPssKb` | {'int': 1736} |
| `trustAnchorsPssKb` | {'int': 1736} |
| `uaGovernorPssKb` | {'int': 1736} |
| `unrecognizedNodeProcesses` | {'int': 1736} |
| `unrecognizedNodePssKb` | {'int': 1736} |
| `unrecognizedOtherPssKb` | {'int': 1736} |
| `webBotAuthPssKb` | {'int': 1736} |
| `websockifyPssKb` | {'int': 1736} |
| `windowRouterPssKb` | {'int': 1736} |
| `x11vncPssKb` | {'int': 1736} |
| `xfcePanelPssKb` | {'int': 1736} |
| `xfwm4PssKb` | {'int': 1736} |
| `xvfbPssKb` | {'int': 1736} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1736 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
