# sandbox_telemetry_parse — 2026-12-28 15:49:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=104278 lines=152
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 67 |
| `process_role_sample` | 67 |
| `store_fuse_start` | 10 |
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
| `chromeBrowserPssKb` | {'int': 67} |
| `chromeGpuPssKb` | {'int': 67} |
| `chromeOtherPssKb` | {'int': 67} |
| `chromeProcesses` | {'int': 67} |
| `chromeProfiles` | {'int': 67} |
| `chromeRendererMaxPssKb` | {'int': 67} |
| `chromeRendererPssKb` | {'int': 67} |
| `chromeRenderers` | {'int': 67} |
| `chromeTabs` | {'int': 67} |
| `chromeTabsProbedProfiles` | {'int': 67} |
| `chromeUtilityPssKb` | {'int': 67} |
| `desktopPssKb` | {'int': 67} |
| `hostPssKb` | {'int': 67} |
| `initMode` | {'str': 67} |
| `kind` | {'str': 67} |
| `memAvailableKb` | {'int': 67} |
| `memTotalKb` | {'int': 67} |
| `memoryTuning` | {'bool': 67} |
| `otherPssKb` | {'int': 67} |
| `processes` | {'int': 67} |
| `pssFallbackProcesses` | {'int': 67} |
| `pssShmemKb` | {'int': 67} |
| `shmemKb` | {'int': 67} |
| `systemdProcesses` | {'int': 67} |
| `systemdPssKb` | {'int': 67} |
| `tmpfsDevShmKb` | {'int': 67} |
| `tmpfsOtherKb` | {'int': 67} |
| `tmpfsRunKb` | {'int': 67} |
| `tmpfsRunUserKb` | {'int': 67} |
| `tmpfsTailnetKb` | {'int': 67} |
| `tmpfsTotalUsedKb` | {'int': 67} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 67} |
| `boundedLogPssKb` | {'int': 67} |
| `boxNodeOtherPssKb` | {'int': 67} |
| `boxSystemPssKb` | {'int': 67} |
| `cookiePersistPssKb` | {'int': 67} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 67} |
| `desktopOtherPssKb` | {'int': 67} |
| `egressTunnelPssKb` | {'int': 67} |
| `execDaemonPrimaryPssKb` | {'int': 67} |
| `execDaemonWindowProcesses` | {'int': 67} |
| `execDaemonWindowPssKb` | {'int': 67} |
| `exitWatchPssKb` | {'int': 67} |
| `kind` | {'str': 67} |
| `memoryTuning` | {'bool': 67} |
| `memoryWatchPssKb` | {'int': 67} |
| `picomPssKb` | {'int': 67} |
| `playwrightServerPssKb` | {'int': 67} |
| `playwrightWorkerPssKb` | {'int': 67} |
| `sandHostPssKb` | {'int': 67} |
| `sessionSyncPssKb` | {'int': 67} |
| `storeFusePssKb` | {'int': 67} |
| `supervisorPssKb` | {'int': 67} |
| `systemdJournaldPssKb` | {'int': 67} |
| `systemdOtherPssKb` | {'int': 67} |
| `trustAnchorsPssKb` | {'int': 67} |
| `uaGovernorPssKb` | {'int': 67} |
| `unrecognizedNodeProcesses` | {'int': 67} |
| `unrecognizedNodePssKb` | {'int': 67} |
| `unrecognizedOtherPssKb` | {'int': 67} |
| `webBotAuthPssKb` | {'int': 67} |
| `websockifyPssKb` | {'int': 67} |
| `windowRouterPssKb` | {'int': 67} |
| `x11vncPssKb` | {'int': 67} |
| `xfcePanelPssKb` | {'int': 67} |
| `xfwm4PssKb` | {'int': 67} |
| `xvfbPssKb` | {'int': 67} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 10} |
| `kind` | {'str': 10} |
| `source` | {'str': 10} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=67 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
