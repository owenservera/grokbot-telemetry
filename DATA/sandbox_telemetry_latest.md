# sandbox_telemetry_parse — 2026-12-29 01:19:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=753746 lines=1078
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 486 |
| `process_role_sample` | 486 |
| `store_fuse_start` | 98 |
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
| `chromeBrowserPssKb` | {'int': 486} |
| `chromeGpuPssKb` | {'int': 486} |
| `chromeOtherPssKb` | {'int': 486} |
| `chromeProcesses` | {'int': 486} |
| `chromeProfiles` | {'int': 486} |
| `chromeRendererMaxPssKb` | {'int': 486} |
| `chromeRendererPssKb` | {'int': 486} |
| `chromeRenderers` | {'int': 486} |
| `chromeTabs` | {'int': 486} |
| `chromeTabsProbedProfiles` | {'int': 486} |
| `chromeUtilityPssKb` | {'int': 486} |
| `desktopPssKb` | {'int': 486} |
| `hostPssKb` | {'int': 486} |
| `initMode` | {'str': 486} |
| `kind` | {'str': 486} |
| `memAvailableKb` | {'int': 486} |
| `memTotalKb` | {'int': 486} |
| `memoryTuning` | {'bool': 486} |
| `otherPssKb` | {'int': 486} |
| `processes` | {'int': 486} |
| `pssFallbackProcesses` | {'int': 486} |
| `pssShmemKb` | {'int': 486} |
| `shmemKb` | {'int': 486} |
| `systemdProcesses` | {'int': 486} |
| `systemdPssKb` | {'int': 486} |
| `tmpfsDevShmKb` | {'int': 486} |
| `tmpfsOtherKb` | {'int': 486} |
| `tmpfsRunKb` | {'int': 486} |
| `tmpfsRunUserKb` | {'int': 486} |
| `tmpfsTailnetKb` | {'int': 486} |
| `tmpfsTotalUsedKb` | {'int': 486} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 486} |
| `boundedLogPssKb` | {'int': 486} |
| `boxNodeOtherPssKb` | {'int': 486} |
| `boxSystemPssKb` | {'int': 486} |
| `cookiePersistPssKb` | {'int': 486} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 486} |
| `desktopOtherPssKb` | {'int': 486} |
| `egressTunnelPssKb` | {'int': 486} |
| `execDaemonPrimaryPssKb` | {'int': 486} |
| `execDaemonWindowProcesses` | {'int': 486} |
| `execDaemonWindowPssKb` | {'int': 486} |
| `exitWatchPssKb` | {'int': 486} |
| `kind` | {'str': 486} |
| `memoryTuning` | {'bool': 486} |
| `memoryWatchPssKb` | {'int': 486} |
| `picomPssKb` | {'int': 486} |
| `playwrightServerPssKb` | {'int': 486} |
| `playwrightWorkerPssKb` | {'int': 486} |
| `sandHostPssKb` | {'int': 486} |
| `sessionSyncPssKb` | {'int': 486} |
| `storeFusePssKb` | {'int': 486} |
| `supervisorPssKb` | {'int': 486} |
| `systemdJournaldPssKb` | {'int': 486} |
| `systemdOtherPssKb` | {'int': 486} |
| `trustAnchorsPssKb` | {'int': 486} |
| `uaGovernorPssKb` | {'int': 486} |
| `unrecognizedNodeProcesses` | {'int': 486} |
| `unrecognizedNodePssKb` | {'int': 486} |
| `unrecognizedOtherPssKb` | {'int': 486} |
| `webBotAuthPssKb` | {'int': 486} |
| `websockifyPssKb` | {'int': 486} |
| `windowRouterPssKb` | {'int': 486} |
| `x11vncPssKb` | {'int': 486} |
| `xfcePanelPssKb` | {'int': 486} |
| `xfwm4PssKb` | {'int': 486} |
| `xvfbPssKb` | {'int': 486} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 98} |
| `kind` | {'str': 98} |
| `source` | {'str': 98} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=486 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
