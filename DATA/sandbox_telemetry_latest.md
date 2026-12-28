# sandbox_telemetry_parse — 2026-12-28 23:13:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=608097 lines=873
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 392 |
| `process_role_sample` | 392 |
| `store_fuse_start` | 81 |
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
| `chromeBrowserPssKb` | {'int': 392} |
| `chromeGpuPssKb` | {'int': 392} |
| `chromeOtherPssKb` | {'int': 392} |
| `chromeProcesses` | {'int': 392} |
| `chromeProfiles` | {'int': 392} |
| `chromeRendererMaxPssKb` | {'int': 392} |
| `chromeRendererPssKb` | {'int': 392} |
| `chromeRenderers` | {'int': 392} |
| `chromeTabs` | {'int': 392} |
| `chromeTabsProbedProfiles` | {'int': 392} |
| `chromeUtilityPssKb` | {'int': 392} |
| `desktopPssKb` | {'int': 392} |
| `hostPssKb` | {'int': 392} |
| `initMode` | {'str': 392} |
| `kind` | {'str': 392} |
| `memAvailableKb` | {'int': 392} |
| `memTotalKb` | {'int': 392} |
| `memoryTuning` | {'bool': 392} |
| `otherPssKb` | {'int': 392} |
| `processes` | {'int': 392} |
| `pssFallbackProcesses` | {'int': 392} |
| `pssShmemKb` | {'int': 392} |
| `shmemKb` | {'int': 392} |
| `systemdProcesses` | {'int': 392} |
| `systemdPssKb` | {'int': 392} |
| `tmpfsDevShmKb` | {'int': 392} |
| `tmpfsOtherKb` | {'int': 392} |
| `tmpfsRunKb` | {'int': 392} |
| `tmpfsRunUserKb` | {'int': 392} |
| `tmpfsTailnetKb` | {'int': 392} |
| `tmpfsTotalUsedKb` | {'int': 392} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 392} |
| `boundedLogPssKb` | {'int': 392} |
| `boxNodeOtherPssKb` | {'int': 392} |
| `boxSystemPssKb` | {'int': 392} |
| `cookiePersistPssKb` | {'int': 392} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 392} |
| `desktopOtherPssKb` | {'int': 392} |
| `egressTunnelPssKb` | {'int': 392} |
| `execDaemonPrimaryPssKb` | {'int': 392} |
| `execDaemonWindowProcesses` | {'int': 392} |
| `execDaemonWindowPssKb` | {'int': 392} |
| `exitWatchPssKb` | {'int': 392} |
| `kind` | {'str': 392} |
| `memoryTuning` | {'bool': 392} |
| `memoryWatchPssKb` | {'int': 392} |
| `picomPssKb` | {'int': 392} |
| `playwrightServerPssKb` | {'int': 392} |
| `playwrightWorkerPssKb` | {'int': 392} |
| `sandHostPssKb` | {'int': 392} |
| `sessionSyncPssKb` | {'int': 392} |
| `storeFusePssKb` | {'int': 392} |
| `supervisorPssKb` | {'int': 392} |
| `systemdJournaldPssKb` | {'int': 392} |
| `systemdOtherPssKb` | {'int': 392} |
| `trustAnchorsPssKb` | {'int': 392} |
| `uaGovernorPssKb` | {'int': 392} |
| `unrecognizedNodeProcesses` | {'int': 392} |
| `unrecognizedNodePssKb` | {'int': 392} |
| `unrecognizedOtherPssKb` | {'int': 392} |
| `webBotAuthPssKb` | {'int': 392} |
| `websockifyPssKb` | {'int': 392} |
| `windowRouterPssKb` | {'int': 392} |
| `x11vncPssKb` | {'int': 392} |
| `xfcePanelPssKb` | {'int': 392} |
| `xfwm4PssKb` | {'int': 392} |
| `xvfbPssKb` | {'int': 392} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 81} |
| `kind` | {'str': 81} |
| `source` | {'str': 81} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=392 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
