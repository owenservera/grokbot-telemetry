# sandbox_telemetry_parse — 2026-12-29 03:40:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=904417 lines=1296
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 583 |
| `process_role_sample` | 583 |
| `store_fuse_start` | 122 |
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
| `chromeBrowserPssKb` | {'int': 583} |
| `chromeGpuPssKb` | {'int': 583} |
| `chromeOtherPssKb` | {'int': 583} |
| `chromeProcesses` | {'int': 583} |
| `chromeProfiles` | {'int': 583} |
| `chromeRendererMaxPssKb` | {'int': 583} |
| `chromeRendererPssKb` | {'int': 583} |
| `chromeRenderers` | {'int': 583} |
| `chromeTabs` | {'int': 583} |
| `chromeTabsProbedProfiles` | {'int': 583} |
| `chromeUtilityPssKb` | {'int': 583} |
| `desktopPssKb` | {'int': 583} |
| `hostPssKb` | {'int': 583} |
| `initMode` | {'str': 583} |
| `kind` | {'str': 583} |
| `memAvailableKb` | {'int': 583} |
| `memTotalKb` | {'int': 583} |
| `memoryTuning` | {'bool': 583} |
| `otherPssKb` | {'int': 583} |
| `processes` | {'int': 583} |
| `pssFallbackProcesses` | {'int': 583} |
| `pssShmemKb` | {'int': 583} |
| `shmemKb` | {'int': 583} |
| `systemdProcesses` | {'int': 583} |
| `systemdPssKb` | {'int': 583} |
| `tmpfsDevShmKb` | {'int': 583} |
| `tmpfsOtherKb` | {'int': 583} |
| `tmpfsRunKb` | {'int': 583} |
| `tmpfsRunUserKb` | {'int': 583} |
| `tmpfsTailnetKb` | {'int': 583} |
| `tmpfsTotalUsedKb` | {'int': 583} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 583} |
| `boundedLogPssKb` | {'int': 583} |
| `boxNodeOtherPssKb` | {'int': 583} |
| `boxSystemPssKb` | {'int': 583} |
| `cookiePersistPssKb` | {'int': 583} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 583} |
| `desktopOtherPssKb` | {'int': 583} |
| `egressTunnelPssKb` | {'int': 583} |
| `execDaemonPrimaryPssKb` | {'int': 583} |
| `execDaemonWindowProcesses` | {'int': 583} |
| `execDaemonWindowPssKb` | {'int': 583} |
| `exitWatchPssKb` | {'int': 583} |
| `kind` | {'str': 583} |
| `memoryTuning` | {'bool': 583} |
| `memoryWatchPssKb` | {'int': 583} |
| `picomPssKb` | {'int': 583} |
| `playwrightServerPssKb` | {'int': 583} |
| `playwrightWorkerPssKb` | {'int': 583} |
| `sandHostPssKb` | {'int': 583} |
| `sessionSyncPssKb` | {'int': 583} |
| `storeFusePssKb` | {'int': 583} |
| `supervisorPssKb` | {'int': 583} |
| `systemdJournaldPssKb` | {'int': 583} |
| `systemdOtherPssKb` | {'int': 583} |
| `trustAnchorsPssKb` | {'int': 583} |
| `uaGovernorPssKb` | {'int': 583} |
| `unrecognizedNodeProcesses` | {'int': 583} |
| `unrecognizedNodePssKb` | {'int': 583} |
| `unrecognizedOtherPssKb` | {'int': 583} |
| `webBotAuthPssKb` | {'int': 583} |
| `websockifyPssKb` | {'int': 583} |
| `windowRouterPssKb` | {'int': 583} |
| `x11vncPssKb` | {'int': 583} |
| `xfcePanelPssKb` | {'int': 583} |
| `xfwm4PssKb` | {'int': 583} |
| `xvfbPssKb` | {'int': 583} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 122} |
| `kind` | {'str': 122} |
| `source` | {'str': 122} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=583 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
