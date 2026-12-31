# sandbox_telemetry_parse — 2026-12-31 07:00:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4301426 lines=6118
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2776 |
| `process_role_sample` | 2776 |
| `store_fuse_start` | 554 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2776} |
| `chromeGpuPssKb` | {'int': 2776} |
| `chromeOtherPssKb` | {'int': 2776} |
| `chromeProcesses` | {'int': 2776} |
| `chromeProfiles` | {'int': 2776} |
| `chromeRendererMaxPssKb` | {'int': 2776} |
| `chromeRendererPssKb` | {'int': 2776} |
| `chromeRenderers` | {'int': 2776} |
| `chromeTabs` | {'int': 2776} |
| `chromeTabsProbedProfiles` | {'int': 2776} |
| `chromeUtilityPssKb` | {'int': 2776} |
| `desktopPssKb` | {'int': 2776} |
| `hostPssKb` | {'int': 2776} |
| `initMode` | {'str': 2776} |
| `kind` | {'str': 2776} |
| `memAvailableKb` | {'int': 2776} |
| `memTotalKb` | {'int': 2776} |
| `memoryTuning` | {'bool': 2776} |
| `otherPssKb` | {'int': 2776} |
| `processes` | {'int': 2776} |
| `pssFallbackProcesses` | {'int': 2776} |
| `pssShmemKb` | {'int': 2776} |
| `shmemKb` | {'int': 2776} |
| `systemdProcesses` | {'int': 2776} |
| `systemdPssKb` | {'int': 2776} |
| `tmpfsDevShmKb` | {'int': 2776} |
| `tmpfsOtherKb` | {'int': 2776} |
| `tmpfsRunKb` | {'int': 2776} |
| `tmpfsRunUserKb` | {'int': 2776} |
| `tmpfsTailnetKb` | {'int': 2776} |
| `tmpfsTotalUsedKb` | {'int': 2776} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2776} |
| `boundedLogPssKb` | {'int': 2776} |
| `boxNodeOtherPssKb` | {'int': 2776} |
| `boxSystemPssKb` | {'int': 2776} |
| `cookiePersistPssKb` | {'int': 2776} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2776} |
| `desktopOtherPssKb` | {'int': 2776} |
| `egressTunnelPssKb` | {'int': 2776} |
| `execDaemonPrimaryPssKb` | {'int': 2776} |
| `execDaemonWindowProcesses` | {'int': 2776} |
| `execDaemonWindowPssKb` | {'int': 2776} |
| `exitWatchPssKb` | {'int': 2776} |
| `kind` | {'str': 2776} |
| `memoryTuning` | {'bool': 2776} |
| `memoryWatchPssKb` | {'int': 2776} |
| `picomPssKb` | {'int': 2776} |
| `playwrightServerPssKb` | {'int': 2776} |
| `playwrightWorkerPssKb` | {'int': 2776} |
| `sandHostPssKb` | {'int': 2776} |
| `sessionSyncPssKb` | {'int': 2776} |
| `storeFusePssKb` | {'int': 2776} |
| `supervisorPssKb` | {'int': 2776} |
| `systemdJournaldPssKb` | {'int': 2776} |
| `systemdOtherPssKb` | {'int': 2776} |
| `trustAnchorsPssKb` | {'int': 2776} |
| `uaGovernorPssKb` | {'int': 2776} |
| `unrecognizedNodeProcesses` | {'int': 2776} |
| `unrecognizedNodePssKb` | {'int': 2776} |
| `unrecognizedOtherPssKb` | {'int': 2776} |
| `webBotAuthPssKb` | {'int': 2776} |
| `websockifyPssKb` | {'int': 2776} |
| `windowRouterPssKb` | {'int': 2776} |
| `x11vncPssKb` | {'int': 2776} |
| `xfcePanelPssKb` | {'int': 2776} |
| `xfwm4PssKb` | {'int': 2776} |
| `xvfbPssKb` | {'int': 2776} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 554} |
| `kind` | {'str': 554} |
| `source` | {'str': 554} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2776 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
