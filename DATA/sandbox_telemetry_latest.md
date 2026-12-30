# sandbox_telemetry_parse — 2026-12-30 05:46:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2641374 lines=3751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1705 |
| `process_role_sample` | 1705 |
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
| `chromeBrowserPssKb` | {'int': 1705} |
| `chromeGpuPssKb` | {'int': 1705} |
| `chromeOtherPssKb` | {'int': 1705} |
| `chromeProcesses` | {'int': 1705} |
| `chromeProfiles` | {'int': 1705} |
| `chromeRendererMaxPssKb` | {'int': 1705} |
| `chromeRendererPssKb` | {'int': 1705} |
| `chromeRenderers` | {'int': 1705} |
| `chromeTabs` | {'int': 1705} |
| `chromeTabsProbedProfiles` | {'int': 1705} |
| `chromeUtilityPssKb` | {'int': 1705} |
| `desktopPssKb` | {'int': 1705} |
| `hostPssKb` | {'int': 1705} |
| `initMode` | {'str': 1705} |
| `kind` | {'str': 1705} |
| `memAvailableKb` | {'int': 1705} |
| `memTotalKb` | {'int': 1705} |
| `memoryTuning` | {'bool': 1705} |
| `otherPssKb` | {'int': 1705} |
| `processes` | {'int': 1705} |
| `pssFallbackProcesses` | {'int': 1705} |
| `pssShmemKb` | {'int': 1705} |
| `shmemKb` | {'int': 1705} |
| `systemdProcesses` | {'int': 1705} |
| `systemdPssKb` | {'int': 1705} |
| `tmpfsDevShmKb` | {'int': 1705} |
| `tmpfsOtherKb` | {'int': 1705} |
| `tmpfsRunKb` | {'int': 1705} |
| `tmpfsRunUserKb` | {'int': 1705} |
| `tmpfsTailnetKb` | {'int': 1705} |
| `tmpfsTotalUsedKb` | {'int': 1705} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1705} |
| `boundedLogPssKb` | {'int': 1705} |
| `boxNodeOtherPssKb` | {'int': 1705} |
| `boxSystemPssKb` | {'int': 1705} |
| `cookiePersistPssKb` | {'int': 1705} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1705} |
| `desktopOtherPssKb` | {'int': 1705} |
| `egressTunnelPssKb` | {'int': 1705} |
| `execDaemonPrimaryPssKb` | {'int': 1705} |
| `execDaemonWindowProcesses` | {'int': 1705} |
| `execDaemonWindowPssKb` | {'int': 1705} |
| `exitWatchPssKb` | {'int': 1705} |
| `kind` | {'str': 1705} |
| `memoryTuning` | {'bool': 1705} |
| `memoryWatchPssKb` | {'int': 1705} |
| `picomPssKb` | {'int': 1705} |
| `playwrightServerPssKb` | {'int': 1705} |
| `playwrightWorkerPssKb` | {'int': 1705} |
| `sandHostPssKb` | {'int': 1705} |
| `sessionSyncPssKb` | {'int': 1705} |
| `storeFusePssKb` | {'int': 1705} |
| `supervisorPssKb` | {'int': 1705} |
| `systemdJournaldPssKb` | {'int': 1705} |
| `systemdOtherPssKb` | {'int': 1705} |
| `trustAnchorsPssKb` | {'int': 1705} |
| `uaGovernorPssKb` | {'int': 1705} |
| `unrecognizedNodeProcesses` | {'int': 1705} |
| `unrecognizedNodePssKb` | {'int': 1705} |
| `unrecognizedOtherPssKb` | {'int': 1705} |
| `webBotAuthPssKb` | {'int': 1705} |
| `websockifyPssKb` | {'int': 1705} |
| `windowRouterPssKb` | {'int': 1705} |
| `x11vncPssKb` | {'int': 1705} |
| `xfcePanelPssKb` | {'int': 1705} |
| `xfwm4PssKb` | {'int': 1705} |
| `xvfbPssKb` | {'int': 1705} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1705 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
