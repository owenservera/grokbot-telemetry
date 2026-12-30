# sandbox_telemetry_parse — 2026-12-30 05:40:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2632176 lines=3739
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1699 |
| `process_role_sample` | 1699 |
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
| `chromeBrowserPssKb` | {'int': 1699} |
| `chromeGpuPssKb` | {'int': 1699} |
| `chromeOtherPssKb` | {'int': 1699} |
| `chromeProcesses` | {'int': 1699} |
| `chromeProfiles` | {'int': 1699} |
| `chromeRendererMaxPssKb` | {'int': 1699} |
| `chromeRendererPssKb` | {'int': 1699} |
| `chromeRenderers` | {'int': 1699} |
| `chromeTabs` | {'int': 1699} |
| `chromeTabsProbedProfiles` | {'int': 1699} |
| `chromeUtilityPssKb` | {'int': 1699} |
| `desktopPssKb` | {'int': 1699} |
| `hostPssKb` | {'int': 1699} |
| `initMode` | {'str': 1699} |
| `kind` | {'str': 1699} |
| `memAvailableKb` | {'int': 1699} |
| `memTotalKb` | {'int': 1699} |
| `memoryTuning` | {'bool': 1699} |
| `otherPssKb` | {'int': 1699} |
| `processes` | {'int': 1699} |
| `pssFallbackProcesses` | {'int': 1699} |
| `pssShmemKb` | {'int': 1699} |
| `shmemKb` | {'int': 1699} |
| `systemdProcesses` | {'int': 1699} |
| `systemdPssKb` | {'int': 1699} |
| `tmpfsDevShmKb` | {'int': 1699} |
| `tmpfsOtherKb` | {'int': 1699} |
| `tmpfsRunKb` | {'int': 1699} |
| `tmpfsRunUserKb` | {'int': 1699} |
| `tmpfsTailnetKb` | {'int': 1699} |
| `tmpfsTotalUsedKb` | {'int': 1699} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1699} |
| `boundedLogPssKb` | {'int': 1699} |
| `boxNodeOtherPssKb` | {'int': 1699} |
| `boxSystemPssKb` | {'int': 1699} |
| `cookiePersistPssKb` | {'int': 1699} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1699} |
| `desktopOtherPssKb` | {'int': 1699} |
| `egressTunnelPssKb` | {'int': 1699} |
| `execDaemonPrimaryPssKb` | {'int': 1699} |
| `execDaemonWindowProcesses` | {'int': 1699} |
| `execDaemonWindowPssKb` | {'int': 1699} |
| `exitWatchPssKb` | {'int': 1699} |
| `kind` | {'str': 1699} |
| `memoryTuning` | {'bool': 1699} |
| `memoryWatchPssKb` | {'int': 1699} |
| `picomPssKb` | {'int': 1699} |
| `playwrightServerPssKb` | {'int': 1699} |
| `playwrightWorkerPssKb` | {'int': 1699} |
| `sandHostPssKb` | {'int': 1699} |
| `sessionSyncPssKb` | {'int': 1699} |
| `storeFusePssKb` | {'int': 1699} |
| `supervisorPssKb` | {'int': 1699} |
| `systemdJournaldPssKb` | {'int': 1699} |
| `systemdOtherPssKb` | {'int': 1699} |
| `trustAnchorsPssKb` | {'int': 1699} |
| `uaGovernorPssKb` | {'int': 1699} |
| `unrecognizedNodeProcesses` | {'int': 1699} |
| `unrecognizedNodePssKb` | {'int': 1699} |
| `unrecognizedOtherPssKb` | {'int': 1699} |
| `webBotAuthPssKb` | {'int': 1699} |
| `websockifyPssKb` | {'int': 1699} |
| `windowRouterPssKb` | {'int': 1699} |
| `x11vncPssKb` | {'int': 1699} |
| `xfcePanelPssKb` | {'int': 1699} |
| `xfwm4PssKb` | {'int': 1699} |
| `xvfbPssKb` | {'int': 1699} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1699 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
