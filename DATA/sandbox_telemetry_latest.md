# sandbox_telemetry_parse — 2026-12-30 18:13:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3459590 lines=4916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2233 |
| `process_role_sample` | 2233 |
| `store_fuse_start` | 442 |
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
| `chromeBrowserPssKb` | {'int': 2233} |
| `chromeGpuPssKb` | {'int': 2233} |
| `chromeOtherPssKb` | {'int': 2233} |
| `chromeProcesses` | {'int': 2233} |
| `chromeProfiles` | {'int': 2233} |
| `chromeRendererMaxPssKb` | {'int': 2233} |
| `chromeRendererPssKb` | {'int': 2233} |
| `chromeRenderers` | {'int': 2233} |
| `chromeTabs` | {'int': 2233} |
| `chromeTabsProbedProfiles` | {'int': 2233} |
| `chromeUtilityPssKb` | {'int': 2233} |
| `desktopPssKb` | {'int': 2233} |
| `hostPssKb` | {'int': 2233} |
| `initMode` | {'str': 2233} |
| `kind` | {'str': 2233} |
| `memAvailableKb` | {'int': 2233} |
| `memTotalKb` | {'int': 2233} |
| `memoryTuning` | {'bool': 2233} |
| `otherPssKb` | {'int': 2233} |
| `processes` | {'int': 2233} |
| `pssFallbackProcesses` | {'int': 2233} |
| `pssShmemKb` | {'int': 2233} |
| `shmemKb` | {'int': 2233} |
| `systemdProcesses` | {'int': 2233} |
| `systemdPssKb` | {'int': 2233} |
| `tmpfsDevShmKb` | {'int': 2233} |
| `tmpfsOtherKb` | {'int': 2233} |
| `tmpfsRunKb` | {'int': 2233} |
| `tmpfsRunUserKb` | {'int': 2233} |
| `tmpfsTailnetKb` | {'int': 2233} |
| `tmpfsTotalUsedKb` | {'int': 2233} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2233} |
| `boundedLogPssKb` | {'int': 2233} |
| `boxNodeOtherPssKb` | {'int': 2233} |
| `boxSystemPssKb` | {'int': 2233} |
| `cookiePersistPssKb` | {'int': 2233} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2233} |
| `desktopOtherPssKb` | {'int': 2233} |
| `egressTunnelPssKb` | {'int': 2233} |
| `execDaemonPrimaryPssKb` | {'int': 2233} |
| `execDaemonWindowProcesses` | {'int': 2233} |
| `execDaemonWindowPssKb` | {'int': 2233} |
| `exitWatchPssKb` | {'int': 2233} |
| `kind` | {'str': 2233} |
| `memoryTuning` | {'bool': 2233} |
| `memoryWatchPssKb` | {'int': 2233} |
| `picomPssKb` | {'int': 2233} |
| `playwrightServerPssKb` | {'int': 2233} |
| `playwrightWorkerPssKb` | {'int': 2233} |
| `sandHostPssKb` | {'int': 2233} |
| `sessionSyncPssKb` | {'int': 2233} |
| `storeFusePssKb` | {'int': 2233} |
| `supervisorPssKb` | {'int': 2233} |
| `systemdJournaldPssKb` | {'int': 2233} |
| `systemdOtherPssKb` | {'int': 2233} |
| `trustAnchorsPssKb` | {'int': 2233} |
| `uaGovernorPssKb` | {'int': 2233} |
| `unrecognizedNodeProcesses` | {'int': 2233} |
| `unrecognizedNodePssKb` | {'int': 2233} |
| `unrecognizedOtherPssKb` | {'int': 2233} |
| `webBotAuthPssKb` | {'int': 2233} |
| `websockifyPssKb` | {'int': 2233} |
| `windowRouterPssKb` | {'int': 2233} |
| `x11vncPssKb` | {'int': 2233} |
| `xfcePanelPssKb` | {'int': 2233} |
| `xfwm4PssKb` | {'int': 2233} |
| `xvfbPssKb` | {'int': 2233} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 442} |
| `kind` | {'str': 442} |
| `source` | {'str': 442} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2233 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
