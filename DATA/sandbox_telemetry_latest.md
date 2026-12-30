# sandbox_telemetry_parse — 2026-12-30 09:43:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2910691 lines=4131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1879 |
| `process_role_sample` | 1879 |
| `store_fuse_start` | 365 |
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
| `chromeBrowserPssKb` | {'int': 1879} |
| `chromeGpuPssKb` | {'int': 1879} |
| `chromeOtherPssKb` | {'int': 1879} |
| `chromeProcesses` | {'int': 1879} |
| `chromeProfiles` | {'int': 1879} |
| `chromeRendererMaxPssKb` | {'int': 1879} |
| `chromeRendererPssKb` | {'int': 1879} |
| `chromeRenderers` | {'int': 1879} |
| `chromeTabs` | {'int': 1879} |
| `chromeTabsProbedProfiles` | {'int': 1879} |
| `chromeUtilityPssKb` | {'int': 1879} |
| `desktopPssKb` | {'int': 1879} |
| `hostPssKb` | {'int': 1879} |
| `initMode` | {'str': 1879} |
| `kind` | {'str': 1879} |
| `memAvailableKb` | {'int': 1879} |
| `memTotalKb` | {'int': 1879} |
| `memoryTuning` | {'bool': 1879} |
| `otherPssKb` | {'int': 1879} |
| `processes` | {'int': 1879} |
| `pssFallbackProcesses` | {'int': 1879} |
| `pssShmemKb` | {'int': 1879} |
| `shmemKb` | {'int': 1879} |
| `systemdProcesses` | {'int': 1879} |
| `systemdPssKb` | {'int': 1879} |
| `tmpfsDevShmKb` | {'int': 1879} |
| `tmpfsOtherKb` | {'int': 1879} |
| `tmpfsRunKb` | {'int': 1879} |
| `tmpfsRunUserKb` | {'int': 1879} |
| `tmpfsTailnetKb` | {'int': 1879} |
| `tmpfsTotalUsedKb` | {'int': 1879} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1879} |
| `boundedLogPssKb` | {'int': 1879} |
| `boxNodeOtherPssKb` | {'int': 1879} |
| `boxSystemPssKb` | {'int': 1879} |
| `cookiePersistPssKb` | {'int': 1879} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1879} |
| `desktopOtherPssKb` | {'int': 1879} |
| `egressTunnelPssKb` | {'int': 1879} |
| `execDaemonPrimaryPssKb` | {'int': 1879} |
| `execDaemonWindowProcesses` | {'int': 1879} |
| `execDaemonWindowPssKb` | {'int': 1879} |
| `exitWatchPssKb` | {'int': 1879} |
| `kind` | {'str': 1879} |
| `memoryTuning` | {'bool': 1879} |
| `memoryWatchPssKb` | {'int': 1879} |
| `picomPssKb` | {'int': 1879} |
| `playwrightServerPssKb` | {'int': 1879} |
| `playwrightWorkerPssKb` | {'int': 1879} |
| `sandHostPssKb` | {'int': 1879} |
| `sessionSyncPssKb` | {'int': 1879} |
| `storeFusePssKb` | {'int': 1879} |
| `supervisorPssKb` | {'int': 1879} |
| `systemdJournaldPssKb` | {'int': 1879} |
| `systemdOtherPssKb` | {'int': 1879} |
| `trustAnchorsPssKb` | {'int': 1879} |
| `uaGovernorPssKb` | {'int': 1879} |
| `unrecognizedNodeProcesses` | {'int': 1879} |
| `unrecognizedNodePssKb` | {'int': 1879} |
| `unrecognizedOtherPssKb` | {'int': 1879} |
| `webBotAuthPssKb` | {'int': 1879} |
| `websockifyPssKb` | {'int': 1879} |
| `windowRouterPssKb` | {'int': 1879} |
| `x11vncPssKb` | {'int': 1879} |
| `xfcePanelPssKb` | {'int': 1879} |
| `xfwm4PssKb` | {'int': 1879} |
| `xvfbPssKb` | {'int': 1879} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 365} |
| `kind` | {'str': 365} |
| `source` | {'str': 365} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1879 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
