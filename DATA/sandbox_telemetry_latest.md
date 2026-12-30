# sandbox_telemetry_parse — 2026-12-30 03:41:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2500492 lines=3552
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1614 |
| `process_role_sample` | 1614 |
| `store_fuse_start` | 316 |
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
| `chromeBrowserPssKb` | {'int': 1614} |
| `chromeGpuPssKb` | {'int': 1614} |
| `chromeOtherPssKb` | {'int': 1614} |
| `chromeProcesses` | {'int': 1614} |
| `chromeProfiles` | {'int': 1614} |
| `chromeRendererMaxPssKb` | {'int': 1614} |
| `chromeRendererPssKb` | {'int': 1614} |
| `chromeRenderers` | {'int': 1614} |
| `chromeTabs` | {'int': 1614} |
| `chromeTabsProbedProfiles` | {'int': 1614} |
| `chromeUtilityPssKb` | {'int': 1614} |
| `desktopPssKb` | {'int': 1614} |
| `hostPssKb` | {'int': 1614} |
| `initMode` | {'str': 1614} |
| `kind` | {'str': 1614} |
| `memAvailableKb` | {'int': 1614} |
| `memTotalKb` | {'int': 1614} |
| `memoryTuning` | {'bool': 1614} |
| `otherPssKb` | {'int': 1614} |
| `processes` | {'int': 1614} |
| `pssFallbackProcesses` | {'int': 1614} |
| `pssShmemKb` | {'int': 1614} |
| `shmemKb` | {'int': 1614} |
| `systemdProcesses` | {'int': 1614} |
| `systemdPssKb` | {'int': 1614} |
| `tmpfsDevShmKb` | {'int': 1614} |
| `tmpfsOtherKb` | {'int': 1614} |
| `tmpfsRunKb` | {'int': 1614} |
| `tmpfsRunUserKb` | {'int': 1614} |
| `tmpfsTailnetKb` | {'int': 1614} |
| `tmpfsTotalUsedKb` | {'int': 1614} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1614} |
| `boundedLogPssKb` | {'int': 1614} |
| `boxNodeOtherPssKb` | {'int': 1614} |
| `boxSystemPssKb` | {'int': 1614} |
| `cookiePersistPssKb` | {'int': 1614} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1614} |
| `desktopOtherPssKb` | {'int': 1614} |
| `egressTunnelPssKb` | {'int': 1614} |
| `execDaemonPrimaryPssKb` | {'int': 1614} |
| `execDaemonWindowProcesses` | {'int': 1614} |
| `execDaemonWindowPssKb` | {'int': 1614} |
| `exitWatchPssKb` | {'int': 1614} |
| `kind` | {'str': 1614} |
| `memoryTuning` | {'bool': 1614} |
| `memoryWatchPssKb` | {'int': 1614} |
| `picomPssKb` | {'int': 1614} |
| `playwrightServerPssKb` | {'int': 1614} |
| `playwrightWorkerPssKb` | {'int': 1614} |
| `sandHostPssKb` | {'int': 1614} |
| `sessionSyncPssKb` | {'int': 1614} |
| `storeFusePssKb` | {'int': 1614} |
| `supervisorPssKb` | {'int': 1614} |
| `systemdJournaldPssKb` | {'int': 1614} |
| `systemdOtherPssKb` | {'int': 1614} |
| `trustAnchorsPssKb` | {'int': 1614} |
| `uaGovernorPssKb` | {'int': 1614} |
| `unrecognizedNodeProcesses` | {'int': 1614} |
| `unrecognizedNodePssKb` | {'int': 1614} |
| `unrecognizedOtherPssKb` | {'int': 1614} |
| `webBotAuthPssKb` | {'int': 1614} |
| `websockifyPssKb` | {'int': 1614} |
| `windowRouterPssKb` | {'int': 1614} |
| `x11vncPssKb` | {'int': 1614} |
| `xfcePanelPssKb` | {'int': 1614} |
| `xfwm4PssKb` | {'int': 1614} |
| `xvfbPssKb` | {'int': 1614} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 316} |
| `kind` | {'str': 316} |
| `source` | {'str': 316} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1614 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
