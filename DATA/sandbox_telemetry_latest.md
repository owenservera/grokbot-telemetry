# sandbox_telemetry_parse — 2026-12-28 16:16:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=133778 lines=195
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 86 |
| `process_role_sample` | 86 |
| `store_fuse_start` | 15 |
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
| `chromeBrowserPssKb` | {'int': 86} |
| `chromeGpuPssKb` | {'int': 86} |
| `chromeOtherPssKb` | {'int': 86} |
| `chromeProcesses` | {'int': 86} |
| `chromeProfiles` | {'int': 86} |
| `chromeRendererMaxPssKb` | {'int': 86} |
| `chromeRendererPssKb` | {'int': 86} |
| `chromeRenderers` | {'int': 86} |
| `chromeTabs` | {'int': 86} |
| `chromeTabsProbedProfiles` | {'int': 86} |
| `chromeUtilityPssKb` | {'int': 86} |
| `desktopPssKb` | {'int': 86} |
| `hostPssKb` | {'int': 86} |
| `initMode` | {'str': 86} |
| `kind` | {'str': 86} |
| `memAvailableKb` | {'int': 86} |
| `memTotalKb` | {'int': 86} |
| `memoryTuning` | {'bool': 86} |
| `otherPssKb` | {'int': 86} |
| `processes` | {'int': 86} |
| `pssFallbackProcesses` | {'int': 86} |
| `pssShmemKb` | {'int': 86} |
| `shmemKb` | {'int': 86} |
| `systemdProcesses` | {'int': 86} |
| `systemdPssKb` | {'int': 86} |
| `tmpfsDevShmKb` | {'int': 86} |
| `tmpfsOtherKb` | {'int': 86} |
| `tmpfsRunKb` | {'int': 86} |
| `tmpfsRunUserKb` | {'int': 86} |
| `tmpfsTailnetKb` | {'int': 86} |
| `tmpfsTotalUsedKb` | {'int': 86} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 86} |
| `boundedLogPssKb` | {'int': 86} |
| `boxNodeOtherPssKb` | {'int': 86} |
| `boxSystemPssKb` | {'int': 86} |
| `cookiePersistPssKb` | {'int': 86} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 86} |
| `desktopOtherPssKb` | {'int': 86} |
| `egressTunnelPssKb` | {'int': 86} |
| `execDaemonPrimaryPssKb` | {'int': 86} |
| `execDaemonWindowProcesses` | {'int': 86} |
| `execDaemonWindowPssKb` | {'int': 86} |
| `exitWatchPssKb` | {'int': 86} |
| `kind` | {'str': 86} |
| `memoryTuning` | {'bool': 86} |
| `memoryWatchPssKb` | {'int': 86} |
| `picomPssKb` | {'int': 86} |
| `playwrightServerPssKb` | {'int': 86} |
| `playwrightWorkerPssKb` | {'int': 86} |
| `sandHostPssKb` | {'int': 86} |
| `sessionSyncPssKb` | {'int': 86} |
| `storeFusePssKb` | {'int': 86} |
| `supervisorPssKb` | {'int': 86} |
| `systemdJournaldPssKb` | {'int': 86} |
| `systemdOtherPssKb` | {'int': 86} |
| `trustAnchorsPssKb` | {'int': 86} |
| `uaGovernorPssKb` | {'int': 86} |
| `unrecognizedNodeProcesses` | {'int': 86} |
| `unrecognizedNodePssKb` | {'int': 86} |
| `unrecognizedOtherPssKb` | {'int': 86} |
| `webBotAuthPssKb` | {'int': 86} |
| `websockifyPssKb` | {'int': 86} |
| `windowRouterPssKb` | {'int': 86} |
| `x11vncPssKb` | {'int': 86} |
| `xfcePanelPssKb` | {'int': 86} |
| `xfwm4PssKb` | {'int': 86} |
| `xvfbPssKb` | {'int': 86} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 15} |
| `kind` | {'str': 15} |
| `source` | {'str': 15} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=86 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
