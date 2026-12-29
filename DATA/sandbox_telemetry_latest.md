# sandbox_telemetry_parse — 2026-12-29 08:08:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1201639 lines=1716
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 775 |
| `process_role_sample` | 775 |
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
| `chromeBrowserPssKb` | {'int': 775} |
| `chromeGpuPssKb` | {'int': 775} |
| `chromeOtherPssKb` | {'int': 775} |
| `chromeProcesses` | {'int': 775} |
| `chromeProfiles` | {'int': 775} |
| `chromeRendererMaxPssKb` | {'int': 775} |
| `chromeRendererPssKb` | {'int': 775} |
| `chromeRenderers` | {'int': 775} |
| `chromeTabs` | {'int': 775} |
| `chromeTabsProbedProfiles` | {'int': 775} |
| `chromeUtilityPssKb` | {'int': 775} |
| `desktopPssKb` | {'int': 775} |
| `hostPssKb` | {'int': 775} |
| `initMode` | {'str': 775} |
| `kind` | {'str': 775} |
| `memAvailableKb` | {'int': 775} |
| `memTotalKb` | {'int': 775} |
| `memoryTuning` | {'bool': 775} |
| `otherPssKb` | {'int': 775} |
| `processes` | {'int': 775} |
| `pssFallbackProcesses` | {'int': 775} |
| `pssShmemKb` | {'int': 775} |
| `shmemKb` | {'int': 775} |
| `systemdProcesses` | {'int': 775} |
| `systemdPssKb` | {'int': 775} |
| `tmpfsDevShmKb` | {'int': 775} |
| `tmpfsOtherKb` | {'int': 775} |
| `tmpfsRunKb` | {'int': 775} |
| `tmpfsRunUserKb` | {'int': 775} |
| `tmpfsTailnetKb` | {'int': 775} |
| `tmpfsTotalUsedKb` | {'int': 775} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 775} |
| `boundedLogPssKb` | {'int': 775} |
| `boxNodeOtherPssKb` | {'int': 775} |
| `boxSystemPssKb` | {'int': 775} |
| `cookiePersistPssKb` | {'int': 775} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 775} |
| `desktopOtherPssKb` | {'int': 775} |
| `egressTunnelPssKb` | {'int': 775} |
| `execDaemonPrimaryPssKb` | {'int': 775} |
| `execDaemonWindowProcesses` | {'int': 775} |
| `execDaemonWindowPssKb` | {'int': 775} |
| `exitWatchPssKb` | {'int': 775} |
| `kind` | {'str': 775} |
| `memoryTuning` | {'bool': 775} |
| `memoryWatchPssKb` | {'int': 775} |
| `picomPssKb` | {'int': 775} |
| `playwrightServerPssKb` | {'int': 775} |
| `playwrightWorkerPssKb` | {'int': 775} |
| `sandHostPssKb` | {'int': 775} |
| `sessionSyncPssKb` | {'int': 775} |
| `storeFusePssKb` | {'int': 775} |
| `supervisorPssKb` | {'int': 775} |
| `systemdJournaldPssKb` | {'int': 775} |
| `systemdOtherPssKb` | {'int': 775} |
| `trustAnchorsPssKb` | {'int': 775} |
| `uaGovernorPssKb` | {'int': 775} |
| `unrecognizedNodeProcesses` | {'int': 775} |
| `unrecognizedNodePssKb` | {'int': 775} |
| `unrecognizedOtherPssKb` | {'int': 775} |
| `webBotAuthPssKb` | {'int': 775} |
| `websockifyPssKb` | {'int': 775} |
| `windowRouterPssKb` | {'int': 775} |
| `x11vncPssKb` | {'int': 775} |
| `xfcePanelPssKb` | {'int': 775} |
| `xfwm4PssKb` | {'int': 775} |
| `xvfbPssKb` | {'int': 775} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 158} |
| `kind` | {'str': 158} |
| `source` | {'str': 158} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=775 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
