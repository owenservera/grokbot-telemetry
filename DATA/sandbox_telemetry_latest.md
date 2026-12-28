# sandbox_telemetry_parse — 2026-12-28 16:29:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=147727 lines=215
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 95 |
| `process_role_sample` | 95 |
| `store_fuse_start` | 17 |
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
| `chromeBrowserPssKb` | {'int': 95} |
| `chromeGpuPssKb` | {'int': 95} |
| `chromeOtherPssKb` | {'int': 95} |
| `chromeProcesses` | {'int': 95} |
| `chromeProfiles` | {'int': 95} |
| `chromeRendererMaxPssKb` | {'int': 95} |
| `chromeRendererPssKb` | {'int': 95} |
| `chromeRenderers` | {'int': 95} |
| `chromeTabs` | {'int': 95} |
| `chromeTabsProbedProfiles` | {'int': 95} |
| `chromeUtilityPssKb` | {'int': 95} |
| `desktopPssKb` | {'int': 95} |
| `hostPssKb` | {'int': 95} |
| `initMode` | {'str': 95} |
| `kind` | {'str': 95} |
| `memAvailableKb` | {'int': 95} |
| `memTotalKb` | {'int': 95} |
| `memoryTuning` | {'bool': 95} |
| `otherPssKb` | {'int': 95} |
| `processes` | {'int': 95} |
| `pssFallbackProcesses` | {'int': 95} |
| `pssShmemKb` | {'int': 95} |
| `shmemKb` | {'int': 95} |
| `systemdProcesses` | {'int': 95} |
| `systemdPssKb` | {'int': 95} |
| `tmpfsDevShmKb` | {'int': 95} |
| `tmpfsOtherKb` | {'int': 95} |
| `tmpfsRunKb` | {'int': 95} |
| `tmpfsRunUserKb` | {'int': 95} |
| `tmpfsTailnetKb` | {'int': 95} |
| `tmpfsTotalUsedKb` | {'int': 95} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 95} |
| `boundedLogPssKb` | {'int': 95} |
| `boxNodeOtherPssKb` | {'int': 95} |
| `boxSystemPssKb` | {'int': 95} |
| `cookiePersistPssKb` | {'int': 95} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 95} |
| `desktopOtherPssKb` | {'int': 95} |
| `egressTunnelPssKb` | {'int': 95} |
| `execDaemonPrimaryPssKb` | {'int': 95} |
| `execDaemonWindowProcesses` | {'int': 95} |
| `execDaemonWindowPssKb` | {'int': 95} |
| `exitWatchPssKb` | {'int': 95} |
| `kind` | {'str': 95} |
| `memoryTuning` | {'bool': 95} |
| `memoryWatchPssKb` | {'int': 95} |
| `picomPssKb` | {'int': 95} |
| `playwrightServerPssKb` | {'int': 95} |
| `playwrightWorkerPssKb` | {'int': 95} |
| `sandHostPssKb` | {'int': 95} |
| `sessionSyncPssKb` | {'int': 95} |
| `storeFusePssKb` | {'int': 95} |
| `supervisorPssKb` | {'int': 95} |
| `systemdJournaldPssKb` | {'int': 95} |
| `systemdOtherPssKb` | {'int': 95} |
| `trustAnchorsPssKb` | {'int': 95} |
| `uaGovernorPssKb` | {'int': 95} |
| `unrecognizedNodeProcesses` | {'int': 95} |
| `unrecognizedNodePssKb` | {'int': 95} |
| `unrecognizedOtherPssKb` | {'int': 95} |
| `webBotAuthPssKb` | {'int': 95} |
| `websockifyPssKb` | {'int': 95} |
| `windowRouterPssKb` | {'int': 95} |
| `x11vncPssKb` | {'int': 95} |
| `xfcePanelPssKb` | {'int': 95} |
| `xfwm4PssKb` | {'int': 95} |
| `xvfbPssKb` | {'int': 95} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 17} |
| `kind` | {'str': 17} |
| `source` | {'str': 17} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=95 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
