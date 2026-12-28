# sandbox_telemetry_parse — 2026-12-28 15:54:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=112019 lines=163
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 72 |
| `process_role_sample` | 72 |
| `store_fuse_start` | 11 |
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
| `chromeBrowserPssKb` | {'int': 72} |
| `chromeGpuPssKb` | {'int': 72} |
| `chromeOtherPssKb` | {'int': 72} |
| `chromeProcesses` | {'int': 72} |
| `chromeProfiles` | {'int': 72} |
| `chromeRendererMaxPssKb` | {'int': 72} |
| `chromeRendererPssKb` | {'int': 72} |
| `chromeRenderers` | {'int': 72} |
| `chromeTabs` | {'int': 72} |
| `chromeTabsProbedProfiles` | {'int': 72} |
| `chromeUtilityPssKb` | {'int': 72} |
| `desktopPssKb` | {'int': 72} |
| `hostPssKb` | {'int': 72} |
| `initMode` | {'str': 72} |
| `kind` | {'str': 72} |
| `memAvailableKb` | {'int': 72} |
| `memTotalKb` | {'int': 72} |
| `memoryTuning` | {'bool': 72} |
| `otherPssKb` | {'int': 72} |
| `processes` | {'int': 72} |
| `pssFallbackProcesses` | {'int': 72} |
| `pssShmemKb` | {'int': 72} |
| `shmemKb` | {'int': 72} |
| `systemdProcesses` | {'int': 72} |
| `systemdPssKb` | {'int': 72} |
| `tmpfsDevShmKb` | {'int': 72} |
| `tmpfsOtherKb` | {'int': 72} |
| `tmpfsRunKb` | {'int': 72} |
| `tmpfsRunUserKb` | {'int': 72} |
| `tmpfsTailnetKb` | {'int': 72} |
| `tmpfsTotalUsedKb` | {'int': 72} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 72} |
| `boundedLogPssKb` | {'int': 72} |
| `boxNodeOtherPssKb` | {'int': 72} |
| `boxSystemPssKb` | {'int': 72} |
| `cookiePersistPssKb` | {'int': 72} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 72} |
| `desktopOtherPssKb` | {'int': 72} |
| `egressTunnelPssKb` | {'int': 72} |
| `execDaemonPrimaryPssKb` | {'int': 72} |
| `execDaemonWindowProcesses` | {'int': 72} |
| `execDaemonWindowPssKb` | {'int': 72} |
| `exitWatchPssKb` | {'int': 72} |
| `kind` | {'str': 72} |
| `memoryTuning` | {'bool': 72} |
| `memoryWatchPssKb` | {'int': 72} |
| `picomPssKb` | {'int': 72} |
| `playwrightServerPssKb` | {'int': 72} |
| `playwrightWorkerPssKb` | {'int': 72} |
| `sandHostPssKb` | {'int': 72} |
| `sessionSyncPssKb` | {'int': 72} |
| `storeFusePssKb` | {'int': 72} |
| `supervisorPssKb` | {'int': 72} |
| `systemdJournaldPssKb` | {'int': 72} |
| `systemdOtherPssKb` | {'int': 72} |
| `trustAnchorsPssKb` | {'int': 72} |
| `uaGovernorPssKb` | {'int': 72} |
| `unrecognizedNodeProcesses` | {'int': 72} |
| `unrecognizedNodePssKb` | {'int': 72} |
| `unrecognizedOtherPssKb` | {'int': 72} |
| `webBotAuthPssKb` | {'int': 72} |
| `websockifyPssKb` | {'int': 72} |
| `windowRouterPssKb` | {'int': 72} |
| `x11vncPssKb` | {'int': 72} |
| `xfcePanelPssKb` | {'int': 72} |
| `xfwm4PssKb` | {'int': 72} |
| `xvfbPssKb` | {'int': 72} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 11} |
| `kind` | {'str': 11} |
| `source` | {'str': 11} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=72 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
