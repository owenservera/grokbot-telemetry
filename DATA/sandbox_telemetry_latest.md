# sandbox_telemetry_parse — 2026-12-30 05:29:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2616846 lines=3719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1689 |
| `process_role_sample` | 1689 |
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
| `chromeBrowserPssKb` | {'int': 1689} |
| `chromeGpuPssKb` | {'int': 1689} |
| `chromeOtherPssKb` | {'int': 1689} |
| `chromeProcesses` | {'int': 1689} |
| `chromeProfiles` | {'int': 1689} |
| `chromeRendererMaxPssKb` | {'int': 1689} |
| `chromeRendererPssKb` | {'int': 1689} |
| `chromeRenderers` | {'int': 1689} |
| `chromeTabs` | {'int': 1689} |
| `chromeTabsProbedProfiles` | {'int': 1689} |
| `chromeUtilityPssKb` | {'int': 1689} |
| `desktopPssKb` | {'int': 1689} |
| `hostPssKb` | {'int': 1689} |
| `initMode` | {'str': 1689} |
| `kind` | {'str': 1689} |
| `memAvailableKb` | {'int': 1689} |
| `memTotalKb` | {'int': 1689} |
| `memoryTuning` | {'bool': 1689} |
| `otherPssKb` | {'int': 1689} |
| `processes` | {'int': 1689} |
| `pssFallbackProcesses` | {'int': 1689} |
| `pssShmemKb` | {'int': 1689} |
| `shmemKb` | {'int': 1689} |
| `systemdProcesses` | {'int': 1689} |
| `systemdPssKb` | {'int': 1689} |
| `tmpfsDevShmKb` | {'int': 1689} |
| `tmpfsOtherKb` | {'int': 1689} |
| `tmpfsRunKb` | {'int': 1689} |
| `tmpfsRunUserKb` | {'int': 1689} |
| `tmpfsTailnetKb` | {'int': 1689} |
| `tmpfsTotalUsedKb` | {'int': 1689} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1689} |
| `boundedLogPssKb` | {'int': 1689} |
| `boxNodeOtherPssKb` | {'int': 1689} |
| `boxSystemPssKb` | {'int': 1689} |
| `cookiePersistPssKb` | {'int': 1689} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1689} |
| `desktopOtherPssKb` | {'int': 1689} |
| `egressTunnelPssKb` | {'int': 1689} |
| `execDaemonPrimaryPssKb` | {'int': 1689} |
| `execDaemonWindowProcesses` | {'int': 1689} |
| `execDaemonWindowPssKb` | {'int': 1689} |
| `exitWatchPssKb` | {'int': 1689} |
| `kind` | {'str': 1689} |
| `memoryTuning` | {'bool': 1689} |
| `memoryWatchPssKb` | {'int': 1689} |
| `picomPssKb` | {'int': 1689} |
| `playwrightServerPssKb` | {'int': 1689} |
| `playwrightWorkerPssKb` | {'int': 1689} |
| `sandHostPssKb` | {'int': 1689} |
| `sessionSyncPssKb` | {'int': 1689} |
| `storeFusePssKb` | {'int': 1689} |
| `supervisorPssKb` | {'int': 1689} |
| `systemdJournaldPssKb` | {'int': 1689} |
| `systemdOtherPssKb` | {'int': 1689} |
| `trustAnchorsPssKb` | {'int': 1689} |
| `uaGovernorPssKb` | {'int': 1689} |
| `unrecognizedNodeProcesses` | {'int': 1689} |
| `unrecognizedNodePssKb` | {'int': 1689} |
| `unrecognizedOtherPssKb` | {'int': 1689} |
| `webBotAuthPssKb` | {'int': 1689} |
| `websockifyPssKb` | {'int': 1689} |
| `windowRouterPssKb` | {'int': 1689} |
| `x11vncPssKb` | {'int': 1689} |
| `xfcePanelPssKb` | {'int': 1689} |
| `xfwm4PssKb` | {'int': 1689} |
| `xvfbPssKb` | {'int': 1689} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1689 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
