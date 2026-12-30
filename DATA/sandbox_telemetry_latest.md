# sandbox_telemetry_parse — 2026-12-30 08:52:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2853272 lines=4048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1842 |
| `process_role_sample` | 1842 |
| `store_fuse_start` | 356 |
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
| `chromeBrowserPssKb` | {'int': 1842} |
| `chromeGpuPssKb` | {'int': 1842} |
| `chromeOtherPssKb` | {'int': 1842} |
| `chromeProcesses` | {'int': 1842} |
| `chromeProfiles` | {'int': 1842} |
| `chromeRendererMaxPssKb` | {'int': 1842} |
| `chromeRendererPssKb` | {'int': 1842} |
| `chromeRenderers` | {'int': 1842} |
| `chromeTabs` | {'int': 1842} |
| `chromeTabsProbedProfiles` | {'int': 1842} |
| `chromeUtilityPssKb` | {'int': 1842} |
| `desktopPssKb` | {'int': 1842} |
| `hostPssKb` | {'int': 1842} |
| `initMode` | {'str': 1842} |
| `kind` | {'str': 1842} |
| `memAvailableKb` | {'int': 1842} |
| `memTotalKb` | {'int': 1842} |
| `memoryTuning` | {'bool': 1842} |
| `otherPssKb` | {'int': 1842} |
| `processes` | {'int': 1842} |
| `pssFallbackProcesses` | {'int': 1842} |
| `pssShmemKb` | {'int': 1842} |
| `shmemKb` | {'int': 1842} |
| `systemdProcesses` | {'int': 1842} |
| `systemdPssKb` | {'int': 1842} |
| `tmpfsDevShmKb` | {'int': 1842} |
| `tmpfsOtherKb` | {'int': 1842} |
| `tmpfsRunKb` | {'int': 1842} |
| `tmpfsRunUserKb` | {'int': 1842} |
| `tmpfsTailnetKb` | {'int': 1842} |
| `tmpfsTotalUsedKb` | {'int': 1842} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1842} |
| `boundedLogPssKb` | {'int': 1842} |
| `boxNodeOtherPssKb` | {'int': 1842} |
| `boxSystemPssKb` | {'int': 1842} |
| `cookiePersistPssKb` | {'int': 1842} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1842} |
| `desktopOtherPssKb` | {'int': 1842} |
| `egressTunnelPssKb` | {'int': 1842} |
| `execDaemonPrimaryPssKb` | {'int': 1842} |
| `execDaemonWindowProcesses` | {'int': 1842} |
| `execDaemonWindowPssKb` | {'int': 1842} |
| `exitWatchPssKb` | {'int': 1842} |
| `kind` | {'str': 1842} |
| `memoryTuning` | {'bool': 1842} |
| `memoryWatchPssKb` | {'int': 1842} |
| `picomPssKb` | {'int': 1842} |
| `playwrightServerPssKb` | {'int': 1842} |
| `playwrightWorkerPssKb` | {'int': 1842} |
| `sandHostPssKb` | {'int': 1842} |
| `sessionSyncPssKb` | {'int': 1842} |
| `storeFusePssKb` | {'int': 1842} |
| `supervisorPssKb` | {'int': 1842} |
| `systemdJournaldPssKb` | {'int': 1842} |
| `systemdOtherPssKb` | {'int': 1842} |
| `trustAnchorsPssKb` | {'int': 1842} |
| `uaGovernorPssKb` | {'int': 1842} |
| `unrecognizedNodeProcesses` | {'int': 1842} |
| `unrecognizedNodePssKb` | {'int': 1842} |
| `unrecognizedOtherPssKb` | {'int': 1842} |
| `webBotAuthPssKb` | {'int': 1842} |
| `websockifyPssKb` | {'int': 1842} |
| `windowRouterPssKb` | {'int': 1842} |
| `x11vncPssKb` | {'int': 1842} |
| `xfcePanelPssKb` | {'int': 1842} |
| `xfwm4PssKb` | {'int': 1842} |
| `xvfbPssKb` | {'int': 1842} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 356} |
| `kind` | {'str': 356} |
| `source` | {'str': 356} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1842 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
