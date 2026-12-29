# sandbox_telemetry_parse — 2026-12-29 18:25:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1879726 lines=2677
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1213 |
| `process_role_sample` | 1213 |
| `store_fuse_start` | 243 |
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
| `chromeBrowserPssKb` | {'int': 1213} |
| `chromeGpuPssKb` | {'int': 1213} |
| `chromeOtherPssKb` | {'int': 1213} |
| `chromeProcesses` | {'int': 1213} |
| `chromeProfiles` | {'int': 1213} |
| `chromeRendererMaxPssKb` | {'int': 1213} |
| `chromeRendererPssKb` | {'int': 1213} |
| `chromeRenderers` | {'int': 1213} |
| `chromeTabs` | {'int': 1213} |
| `chromeTabsProbedProfiles` | {'int': 1213} |
| `chromeUtilityPssKb` | {'int': 1213} |
| `desktopPssKb` | {'int': 1213} |
| `hostPssKb` | {'int': 1213} |
| `initMode` | {'str': 1213} |
| `kind` | {'str': 1213} |
| `memAvailableKb` | {'int': 1213} |
| `memTotalKb` | {'int': 1213} |
| `memoryTuning` | {'bool': 1213} |
| `otherPssKb` | {'int': 1213} |
| `processes` | {'int': 1213} |
| `pssFallbackProcesses` | {'int': 1213} |
| `pssShmemKb` | {'int': 1213} |
| `shmemKb` | {'int': 1213} |
| `systemdProcesses` | {'int': 1213} |
| `systemdPssKb` | {'int': 1213} |
| `tmpfsDevShmKb` | {'int': 1213} |
| `tmpfsOtherKb` | {'int': 1213} |
| `tmpfsRunKb` | {'int': 1213} |
| `tmpfsRunUserKb` | {'int': 1213} |
| `tmpfsTailnetKb` | {'int': 1213} |
| `tmpfsTotalUsedKb` | {'int': 1213} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1213} |
| `boundedLogPssKb` | {'int': 1213} |
| `boxNodeOtherPssKb` | {'int': 1213} |
| `boxSystemPssKb` | {'int': 1213} |
| `cookiePersistPssKb` | {'int': 1213} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1213} |
| `desktopOtherPssKb` | {'int': 1213} |
| `egressTunnelPssKb` | {'int': 1213} |
| `execDaemonPrimaryPssKb` | {'int': 1213} |
| `execDaemonWindowProcesses` | {'int': 1213} |
| `execDaemonWindowPssKb` | {'int': 1213} |
| `exitWatchPssKb` | {'int': 1213} |
| `kind` | {'str': 1213} |
| `memoryTuning` | {'bool': 1213} |
| `memoryWatchPssKb` | {'int': 1213} |
| `picomPssKb` | {'int': 1213} |
| `playwrightServerPssKb` | {'int': 1213} |
| `playwrightWorkerPssKb` | {'int': 1213} |
| `sandHostPssKb` | {'int': 1213} |
| `sessionSyncPssKb` | {'int': 1213} |
| `storeFusePssKb` | {'int': 1213} |
| `supervisorPssKb` | {'int': 1213} |
| `systemdJournaldPssKb` | {'int': 1213} |
| `systemdOtherPssKb` | {'int': 1213} |
| `trustAnchorsPssKb` | {'int': 1213} |
| `uaGovernorPssKb` | {'int': 1213} |
| `unrecognizedNodeProcesses` | {'int': 1213} |
| `unrecognizedNodePssKb` | {'int': 1213} |
| `unrecognizedOtherPssKb` | {'int': 1213} |
| `webBotAuthPssKb` | {'int': 1213} |
| `websockifyPssKb` | {'int': 1213} |
| `windowRouterPssKb` | {'int': 1213} |
| `x11vncPssKb` | {'int': 1213} |
| `xfcePanelPssKb` | {'int': 1213} |
| `xfwm4PssKb` | {'int': 1213} |
| `xvfbPssKb` | {'int': 1213} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 243} |
| `kind` | {'str': 243} |
| `source` | {'str': 243} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1213 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
