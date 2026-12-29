# sandbox_telemetry_parse — 2026-12-29 16:28:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1745247 lines=2490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1126 |
| `process_role_sample` | 1126 |
| `store_fuse_start` | 230 |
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
| `chromeBrowserPssKb` | {'int': 1126} |
| `chromeGpuPssKb` | {'int': 1126} |
| `chromeOtherPssKb` | {'int': 1126} |
| `chromeProcesses` | {'int': 1126} |
| `chromeProfiles` | {'int': 1126} |
| `chromeRendererMaxPssKb` | {'int': 1126} |
| `chromeRendererPssKb` | {'int': 1126} |
| `chromeRenderers` | {'int': 1126} |
| `chromeTabs` | {'int': 1126} |
| `chromeTabsProbedProfiles` | {'int': 1126} |
| `chromeUtilityPssKb` | {'int': 1126} |
| `desktopPssKb` | {'int': 1126} |
| `hostPssKb` | {'int': 1126} |
| `initMode` | {'str': 1126} |
| `kind` | {'str': 1126} |
| `memAvailableKb` | {'int': 1126} |
| `memTotalKb` | {'int': 1126} |
| `memoryTuning` | {'bool': 1126} |
| `otherPssKb` | {'int': 1126} |
| `processes` | {'int': 1126} |
| `pssFallbackProcesses` | {'int': 1126} |
| `pssShmemKb` | {'int': 1126} |
| `shmemKb` | {'int': 1126} |
| `systemdProcesses` | {'int': 1126} |
| `systemdPssKb` | {'int': 1126} |
| `tmpfsDevShmKb` | {'int': 1126} |
| `tmpfsOtherKb` | {'int': 1126} |
| `tmpfsRunKb` | {'int': 1126} |
| `tmpfsRunUserKb` | {'int': 1126} |
| `tmpfsTailnetKb` | {'int': 1126} |
| `tmpfsTotalUsedKb` | {'int': 1126} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1126} |
| `boundedLogPssKb` | {'int': 1126} |
| `boxNodeOtherPssKb` | {'int': 1126} |
| `boxSystemPssKb` | {'int': 1126} |
| `cookiePersistPssKb` | {'int': 1126} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1126} |
| `desktopOtherPssKb` | {'int': 1126} |
| `egressTunnelPssKb` | {'int': 1126} |
| `execDaemonPrimaryPssKb` | {'int': 1126} |
| `execDaemonWindowProcesses` | {'int': 1126} |
| `execDaemonWindowPssKb` | {'int': 1126} |
| `exitWatchPssKb` | {'int': 1126} |
| `kind` | {'str': 1126} |
| `memoryTuning` | {'bool': 1126} |
| `memoryWatchPssKb` | {'int': 1126} |
| `picomPssKb` | {'int': 1126} |
| `playwrightServerPssKb` | {'int': 1126} |
| `playwrightWorkerPssKb` | {'int': 1126} |
| `sandHostPssKb` | {'int': 1126} |
| `sessionSyncPssKb` | {'int': 1126} |
| `storeFusePssKb` | {'int': 1126} |
| `supervisorPssKb` | {'int': 1126} |
| `systemdJournaldPssKb` | {'int': 1126} |
| `systemdOtherPssKb` | {'int': 1126} |
| `trustAnchorsPssKb` | {'int': 1126} |
| `uaGovernorPssKb` | {'int': 1126} |
| `unrecognizedNodeProcesses` | {'int': 1126} |
| `unrecognizedNodePssKb` | {'int': 1126} |
| `unrecognizedOtherPssKb` | {'int': 1126} |
| `webBotAuthPssKb` | {'int': 1126} |
| `websockifyPssKb` | {'int': 1126} |
| `windowRouterPssKb` | {'int': 1126} |
| `x11vncPssKb` | {'int': 1126} |
| `xfcePanelPssKb` | {'int': 1126} |
| `xfwm4PssKb` | {'int': 1126} |
| `xvfbPssKb` | {'int': 1126} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 230} |
| `kind` | {'str': 230} |
| `source` | {'str': 230} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1126 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
