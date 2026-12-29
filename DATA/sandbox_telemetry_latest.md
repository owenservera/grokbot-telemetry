# sandbox_telemetry_parse — 2026-12-29 04:35:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=972286 lines=1389
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 627 |
| `process_role_sample` | 627 |
| `store_fuse_start` | 127 |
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
| `chromeBrowserPssKb` | {'int': 627} |
| `chromeGpuPssKb` | {'int': 627} |
| `chromeOtherPssKb` | {'int': 627} |
| `chromeProcesses` | {'int': 627} |
| `chromeProfiles` | {'int': 627} |
| `chromeRendererMaxPssKb` | {'int': 627} |
| `chromeRendererPssKb` | {'int': 627} |
| `chromeRenderers` | {'int': 627} |
| `chromeTabs` | {'int': 627} |
| `chromeTabsProbedProfiles` | {'int': 627} |
| `chromeUtilityPssKb` | {'int': 627} |
| `desktopPssKb` | {'int': 627} |
| `hostPssKb` | {'int': 627} |
| `initMode` | {'str': 627} |
| `kind` | {'str': 627} |
| `memAvailableKb` | {'int': 627} |
| `memTotalKb` | {'int': 627} |
| `memoryTuning` | {'bool': 627} |
| `otherPssKb` | {'int': 627} |
| `processes` | {'int': 627} |
| `pssFallbackProcesses` | {'int': 627} |
| `pssShmemKb` | {'int': 627} |
| `shmemKb` | {'int': 627} |
| `systemdProcesses` | {'int': 627} |
| `systemdPssKb` | {'int': 627} |
| `tmpfsDevShmKb` | {'int': 627} |
| `tmpfsOtherKb` | {'int': 627} |
| `tmpfsRunKb` | {'int': 627} |
| `tmpfsRunUserKb` | {'int': 627} |
| `tmpfsTailnetKb` | {'int': 627} |
| `tmpfsTotalUsedKb` | {'int': 627} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 627} |
| `boundedLogPssKb` | {'int': 627} |
| `boxNodeOtherPssKb` | {'int': 627} |
| `boxSystemPssKb` | {'int': 627} |
| `cookiePersistPssKb` | {'int': 627} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 627} |
| `desktopOtherPssKb` | {'int': 627} |
| `egressTunnelPssKb` | {'int': 627} |
| `execDaemonPrimaryPssKb` | {'int': 627} |
| `execDaemonWindowProcesses` | {'int': 627} |
| `execDaemonWindowPssKb` | {'int': 627} |
| `exitWatchPssKb` | {'int': 627} |
| `kind` | {'str': 627} |
| `memoryTuning` | {'bool': 627} |
| `memoryWatchPssKb` | {'int': 627} |
| `picomPssKb` | {'int': 627} |
| `playwrightServerPssKb` | {'int': 627} |
| `playwrightWorkerPssKb` | {'int': 627} |
| `sandHostPssKb` | {'int': 627} |
| `sessionSyncPssKb` | {'int': 627} |
| `storeFusePssKb` | {'int': 627} |
| `supervisorPssKb` | {'int': 627} |
| `systemdJournaldPssKb` | {'int': 627} |
| `systemdOtherPssKb` | {'int': 627} |
| `trustAnchorsPssKb` | {'int': 627} |
| `uaGovernorPssKb` | {'int': 627} |
| `unrecognizedNodeProcesses` | {'int': 627} |
| `unrecognizedNodePssKb` | {'int': 627} |
| `unrecognizedOtherPssKb` | {'int': 627} |
| `webBotAuthPssKb` | {'int': 627} |
| `websockifyPssKb` | {'int': 627} |
| `windowRouterPssKb` | {'int': 627} |
| `x11vncPssKb` | {'int': 627} |
| `xfcePanelPssKb` | {'int': 627} |
| `xfwm4PssKb` | {'int': 627} |
| `xvfbPssKb` | {'int': 627} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 127} |
| `kind` | {'str': 127} |
| `source` | {'str': 127} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=627 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
