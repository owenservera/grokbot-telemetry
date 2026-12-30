# sandbox_telemetry_parse — 2026-12-30 20:40:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3623760 lines=5148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2339 |
| `process_role_sample` | 2339 |
| `store_fuse_start` | 460 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2339} |
| `chromeGpuPssKb` | {'int': 2339} |
| `chromeOtherPssKb` | {'int': 2339} |
| `chromeProcesses` | {'int': 2339} |
| `chromeProfiles` | {'int': 2339} |
| `chromeRendererMaxPssKb` | {'int': 2339} |
| `chromeRendererPssKb` | {'int': 2339} |
| `chromeRenderers` | {'int': 2339} |
| `chromeTabs` | {'int': 2339} |
| `chromeTabsProbedProfiles` | {'int': 2339} |
| `chromeUtilityPssKb` | {'int': 2339} |
| `desktopPssKb` | {'int': 2339} |
| `hostPssKb` | {'int': 2339} |
| `initMode` | {'str': 2339} |
| `kind` | {'str': 2339} |
| `memAvailableKb` | {'int': 2339} |
| `memTotalKb` | {'int': 2339} |
| `memoryTuning` | {'bool': 2339} |
| `otherPssKb` | {'int': 2339} |
| `processes` | {'int': 2339} |
| `pssFallbackProcesses` | {'int': 2339} |
| `pssShmemKb` | {'int': 2339} |
| `shmemKb` | {'int': 2339} |
| `systemdProcesses` | {'int': 2339} |
| `systemdPssKb` | {'int': 2339} |
| `tmpfsDevShmKb` | {'int': 2339} |
| `tmpfsOtherKb` | {'int': 2339} |
| `tmpfsRunKb` | {'int': 2339} |
| `tmpfsRunUserKb` | {'int': 2339} |
| `tmpfsTailnetKb` | {'int': 2339} |
| `tmpfsTotalUsedKb` | {'int': 2339} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2339} |
| `boundedLogPssKb` | {'int': 2339} |
| `boxNodeOtherPssKb` | {'int': 2339} |
| `boxSystemPssKb` | {'int': 2339} |
| `cookiePersistPssKb` | {'int': 2339} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2339} |
| `desktopOtherPssKb` | {'int': 2339} |
| `egressTunnelPssKb` | {'int': 2339} |
| `execDaemonPrimaryPssKb` | {'int': 2339} |
| `execDaemonWindowProcesses` | {'int': 2339} |
| `execDaemonWindowPssKb` | {'int': 2339} |
| `exitWatchPssKb` | {'int': 2339} |
| `kind` | {'str': 2339} |
| `memoryTuning` | {'bool': 2339} |
| `memoryWatchPssKb` | {'int': 2339} |
| `picomPssKb` | {'int': 2339} |
| `playwrightServerPssKb` | {'int': 2339} |
| `playwrightWorkerPssKb` | {'int': 2339} |
| `sandHostPssKb` | {'int': 2339} |
| `sessionSyncPssKb` | {'int': 2339} |
| `storeFusePssKb` | {'int': 2339} |
| `supervisorPssKb` | {'int': 2339} |
| `systemdJournaldPssKb` | {'int': 2339} |
| `systemdOtherPssKb` | {'int': 2339} |
| `trustAnchorsPssKb` | {'int': 2339} |
| `uaGovernorPssKb` | {'int': 2339} |
| `unrecognizedNodeProcesses` | {'int': 2339} |
| `unrecognizedNodePssKb` | {'int': 2339} |
| `unrecognizedOtherPssKb` | {'int': 2339} |
| `webBotAuthPssKb` | {'int': 2339} |
| `websockifyPssKb` | {'int': 2339} |
| `windowRouterPssKb` | {'int': 2339} |
| `x11vncPssKb` | {'int': 2339} |
| `xfcePanelPssKb` | {'int': 2339} |
| `xfwm4PssKb` | {'int': 2339} |
| `xvfbPssKb` | {'int': 2339} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 460} |
| `kind` | {'str': 460} |
| `source` | {'str': 460} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2339 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
