# sandbox_telemetry_parse — 2026-12-30 11:32:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3027049 lines=4298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1954 |
| `process_role_sample` | 1954 |
| `store_fuse_start` | 382 |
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
| `chromeBrowserPssKb` | {'int': 1954} |
| `chromeGpuPssKb` | {'int': 1954} |
| `chromeOtherPssKb` | {'int': 1954} |
| `chromeProcesses` | {'int': 1954} |
| `chromeProfiles` | {'int': 1954} |
| `chromeRendererMaxPssKb` | {'int': 1954} |
| `chromeRendererPssKb` | {'int': 1954} |
| `chromeRenderers` | {'int': 1954} |
| `chromeTabs` | {'int': 1954} |
| `chromeTabsProbedProfiles` | {'int': 1954} |
| `chromeUtilityPssKb` | {'int': 1954} |
| `desktopPssKb` | {'int': 1954} |
| `hostPssKb` | {'int': 1954} |
| `initMode` | {'str': 1954} |
| `kind` | {'str': 1954} |
| `memAvailableKb` | {'int': 1954} |
| `memTotalKb` | {'int': 1954} |
| `memoryTuning` | {'bool': 1954} |
| `otherPssKb` | {'int': 1954} |
| `processes` | {'int': 1954} |
| `pssFallbackProcesses` | {'int': 1954} |
| `pssShmemKb` | {'int': 1954} |
| `shmemKb` | {'int': 1954} |
| `systemdProcesses` | {'int': 1954} |
| `systemdPssKb` | {'int': 1954} |
| `tmpfsDevShmKb` | {'int': 1954} |
| `tmpfsOtherKb` | {'int': 1954} |
| `tmpfsRunKb` | {'int': 1954} |
| `tmpfsRunUserKb` | {'int': 1954} |
| `tmpfsTailnetKb` | {'int': 1954} |
| `tmpfsTotalUsedKb` | {'int': 1954} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1954} |
| `boundedLogPssKb` | {'int': 1954} |
| `boxNodeOtherPssKb` | {'int': 1954} |
| `boxSystemPssKb` | {'int': 1954} |
| `cookiePersistPssKb` | {'int': 1954} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1954} |
| `desktopOtherPssKb` | {'int': 1954} |
| `egressTunnelPssKb` | {'int': 1954} |
| `execDaemonPrimaryPssKb` | {'int': 1954} |
| `execDaemonWindowProcesses` | {'int': 1954} |
| `execDaemonWindowPssKb` | {'int': 1954} |
| `exitWatchPssKb` | {'int': 1954} |
| `kind` | {'str': 1954} |
| `memoryTuning` | {'bool': 1954} |
| `memoryWatchPssKb` | {'int': 1954} |
| `picomPssKb` | {'int': 1954} |
| `playwrightServerPssKb` | {'int': 1954} |
| `playwrightWorkerPssKb` | {'int': 1954} |
| `sandHostPssKb` | {'int': 1954} |
| `sessionSyncPssKb` | {'int': 1954} |
| `storeFusePssKb` | {'int': 1954} |
| `supervisorPssKb` | {'int': 1954} |
| `systemdJournaldPssKb` | {'int': 1954} |
| `systemdOtherPssKb` | {'int': 1954} |
| `trustAnchorsPssKb` | {'int': 1954} |
| `uaGovernorPssKb` | {'int': 1954} |
| `unrecognizedNodeProcesses` | {'int': 1954} |
| `unrecognizedNodePssKb` | {'int': 1954} |
| `unrecognizedOtherPssKb` | {'int': 1954} |
| `webBotAuthPssKb` | {'int': 1954} |
| `websockifyPssKb` | {'int': 1954} |
| `windowRouterPssKb` | {'int': 1954} |
| `x11vncPssKb` | {'int': 1954} |
| `xfcePanelPssKb` | {'int': 1954} |
| `xfwm4PssKb` | {'int': 1954} |
| `xvfbPssKb` | {'int': 1954} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 382} |
| `kind` | {'str': 382} |
| `source` | {'str': 382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1954 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
