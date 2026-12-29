# sandbox_telemetry_parse — 2026-12-29 03:01:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=859323 lines=1230
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 554 |
| `process_role_sample` | 554 |
| `store_fuse_start` | 114 |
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
| `chromeBrowserPssKb` | {'int': 554} |
| `chromeGpuPssKb` | {'int': 554} |
| `chromeOtherPssKb` | {'int': 554} |
| `chromeProcesses` | {'int': 554} |
| `chromeProfiles` | {'int': 554} |
| `chromeRendererMaxPssKb` | {'int': 554} |
| `chromeRendererPssKb` | {'int': 554} |
| `chromeRenderers` | {'int': 554} |
| `chromeTabs` | {'int': 554} |
| `chromeTabsProbedProfiles` | {'int': 554} |
| `chromeUtilityPssKb` | {'int': 554} |
| `desktopPssKb` | {'int': 554} |
| `hostPssKb` | {'int': 554} |
| `initMode` | {'str': 554} |
| `kind` | {'str': 554} |
| `memAvailableKb` | {'int': 554} |
| `memTotalKb` | {'int': 554} |
| `memoryTuning` | {'bool': 554} |
| `otherPssKb` | {'int': 554} |
| `processes` | {'int': 554} |
| `pssFallbackProcesses` | {'int': 554} |
| `pssShmemKb` | {'int': 554} |
| `shmemKb` | {'int': 554} |
| `systemdProcesses` | {'int': 554} |
| `systemdPssKb` | {'int': 554} |
| `tmpfsDevShmKb` | {'int': 554} |
| `tmpfsOtherKb` | {'int': 554} |
| `tmpfsRunKb` | {'int': 554} |
| `tmpfsRunUserKb` | {'int': 554} |
| `tmpfsTailnetKb` | {'int': 554} |
| `tmpfsTotalUsedKb` | {'int': 554} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 554} |
| `boundedLogPssKb` | {'int': 554} |
| `boxNodeOtherPssKb` | {'int': 554} |
| `boxSystemPssKb` | {'int': 554} |
| `cookiePersistPssKb` | {'int': 554} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 554} |
| `desktopOtherPssKb` | {'int': 554} |
| `egressTunnelPssKb` | {'int': 554} |
| `execDaemonPrimaryPssKb` | {'int': 554} |
| `execDaemonWindowProcesses` | {'int': 554} |
| `execDaemonWindowPssKb` | {'int': 554} |
| `exitWatchPssKb` | {'int': 554} |
| `kind` | {'str': 554} |
| `memoryTuning` | {'bool': 554} |
| `memoryWatchPssKb` | {'int': 554} |
| `picomPssKb` | {'int': 554} |
| `playwrightServerPssKb` | {'int': 554} |
| `playwrightWorkerPssKb` | {'int': 554} |
| `sandHostPssKb` | {'int': 554} |
| `sessionSyncPssKb` | {'int': 554} |
| `storeFusePssKb` | {'int': 554} |
| `supervisorPssKb` | {'int': 554} |
| `systemdJournaldPssKb` | {'int': 554} |
| `systemdOtherPssKb` | {'int': 554} |
| `trustAnchorsPssKb` | {'int': 554} |
| `uaGovernorPssKb` | {'int': 554} |
| `unrecognizedNodeProcesses` | {'int': 554} |
| `unrecognizedNodePssKb` | {'int': 554} |
| `unrecognizedOtherPssKb` | {'int': 554} |
| `webBotAuthPssKb` | {'int': 554} |
| `websockifyPssKb` | {'int': 554} |
| `windowRouterPssKb` | {'int': 554} |
| `x11vncPssKb` | {'int': 554} |
| `xfcePanelPssKb` | {'int': 554} |
| `xfwm4PssKb` | {'int': 554} |
| `xvfbPssKb` | {'int': 554} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 114} |
| `kind` | {'str': 114} |
| `source` | {'str': 114} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=554 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
