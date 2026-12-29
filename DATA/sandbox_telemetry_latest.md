# sandbox_telemetry_parse — 2026-12-29 08:09:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1203174 lines=1718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 776 |
| `process_role_sample` | 776 |
| `store_fuse_start` | 158 |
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
| `chromeBrowserPssKb` | {'int': 776} |
| `chromeGpuPssKb` | {'int': 776} |
| `chromeOtherPssKb` | {'int': 776} |
| `chromeProcesses` | {'int': 776} |
| `chromeProfiles` | {'int': 776} |
| `chromeRendererMaxPssKb` | {'int': 776} |
| `chromeRendererPssKb` | {'int': 776} |
| `chromeRenderers` | {'int': 776} |
| `chromeTabs` | {'int': 776} |
| `chromeTabsProbedProfiles` | {'int': 776} |
| `chromeUtilityPssKb` | {'int': 776} |
| `desktopPssKb` | {'int': 776} |
| `hostPssKb` | {'int': 776} |
| `initMode` | {'str': 776} |
| `kind` | {'str': 776} |
| `memAvailableKb` | {'int': 776} |
| `memTotalKb` | {'int': 776} |
| `memoryTuning` | {'bool': 776} |
| `otherPssKb` | {'int': 776} |
| `processes` | {'int': 776} |
| `pssFallbackProcesses` | {'int': 776} |
| `pssShmemKb` | {'int': 776} |
| `shmemKb` | {'int': 776} |
| `systemdProcesses` | {'int': 776} |
| `systemdPssKb` | {'int': 776} |
| `tmpfsDevShmKb` | {'int': 776} |
| `tmpfsOtherKb` | {'int': 776} |
| `tmpfsRunKb` | {'int': 776} |
| `tmpfsRunUserKb` | {'int': 776} |
| `tmpfsTailnetKb` | {'int': 776} |
| `tmpfsTotalUsedKb` | {'int': 776} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 776} |
| `boundedLogPssKb` | {'int': 776} |
| `boxNodeOtherPssKb` | {'int': 776} |
| `boxSystemPssKb` | {'int': 776} |
| `cookiePersistPssKb` | {'int': 776} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 776} |
| `desktopOtherPssKb` | {'int': 776} |
| `egressTunnelPssKb` | {'int': 776} |
| `execDaemonPrimaryPssKb` | {'int': 776} |
| `execDaemonWindowProcesses` | {'int': 776} |
| `execDaemonWindowPssKb` | {'int': 776} |
| `exitWatchPssKb` | {'int': 776} |
| `kind` | {'str': 776} |
| `memoryTuning` | {'bool': 776} |
| `memoryWatchPssKb` | {'int': 776} |
| `picomPssKb` | {'int': 776} |
| `playwrightServerPssKb` | {'int': 776} |
| `playwrightWorkerPssKb` | {'int': 776} |
| `sandHostPssKb` | {'int': 776} |
| `sessionSyncPssKb` | {'int': 776} |
| `storeFusePssKb` | {'int': 776} |
| `supervisorPssKb` | {'int': 776} |
| `systemdJournaldPssKb` | {'int': 776} |
| `systemdOtherPssKb` | {'int': 776} |
| `trustAnchorsPssKb` | {'int': 776} |
| `uaGovernorPssKb` | {'int': 776} |
| `unrecognizedNodeProcesses` | {'int': 776} |
| `unrecognizedNodePssKb` | {'int': 776} |
| `unrecognizedOtherPssKb` | {'int': 776} |
| `webBotAuthPssKb` | {'int': 776} |
| `websockifyPssKb` | {'int': 776} |
| `windowRouterPssKb` | {'int': 776} |
| `x11vncPssKb` | {'int': 776} |
| `xfcePanelPssKb` | {'int': 776} |
| `xfwm4PssKb` | {'int': 776} |
| `xvfbPssKb` | {'int': 776} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 158} |
| `kind` | {'str': 158} |
| `source` | {'str': 158} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=776 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
