# sandbox_telemetry_parse — 2026-12-30 04:52:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2576602 lines=3662
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1663 |
| `process_role_sample` | 1663 |
| `store_fuse_start` | 328 |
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
| `chromeBrowserPssKb` | {'int': 1663} |
| `chromeGpuPssKb` | {'int': 1663} |
| `chromeOtherPssKb` | {'int': 1663} |
| `chromeProcesses` | {'int': 1663} |
| `chromeProfiles` | {'int': 1663} |
| `chromeRendererMaxPssKb` | {'int': 1663} |
| `chromeRendererPssKb` | {'int': 1663} |
| `chromeRenderers` | {'int': 1663} |
| `chromeTabs` | {'int': 1663} |
| `chromeTabsProbedProfiles` | {'int': 1663} |
| `chromeUtilityPssKb` | {'int': 1663} |
| `desktopPssKb` | {'int': 1663} |
| `hostPssKb` | {'int': 1663} |
| `initMode` | {'str': 1663} |
| `kind` | {'str': 1663} |
| `memAvailableKb` | {'int': 1663} |
| `memTotalKb` | {'int': 1663} |
| `memoryTuning` | {'bool': 1663} |
| `otherPssKb` | {'int': 1663} |
| `processes` | {'int': 1663} |
| `pssFallbackProcesses` | {'int': 1663} |
| `pssShmemKb` | {'int': 1663} |
| `shmemKb` | {'int': 1663} |
| `systemdProcesses` | {'int': 1663} |
| `systemdPssKb` | {'int': 1663} |
| `tmpfsDevShmKb` | {'int': 1663} |
| `tmpfsOtherKb` | {'int': 1663} |
| `tmpfsRunKb` | {'int': 1663} |
| `tmpfsRunUserKb` | {'int': 1663} |
| `tmpfsTailnetKb` | {'int': 1663} |
| `tmpfsTotalUsedKb` | {'int': 1663} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1663} |
| `boundedLogPssKb` | {'int': 1663} |
| `boxNodeOtherPssKb` | {'int': 1663} |
| `boxSystemPssKb` | {'int': 1663} |
| `cookiePersistPssKb` | {'int': 1663} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1663} |
| `desktopOtherPssKb` | {'int': 1663} |
| `egressTunnelPssKb` | {'int': 1663} |
| `execDaemonPrimaryPssKb` | {'int': 1663} |
| `execDaemonWindowProcesses` | {'int': 1663} |
| `execDaemonWindowPssKb` | {'int': 1663} |
| `exitWatchPssKb` | {'int': 1663} |
| `kind` | {'str': 1663} |
| `memoryTuning` | {'bool': 1663} |
| `memoryWatchPssKb` | {'int': 1663} |
| `picomPssKb` | {'int': 1663} |
| `playwrightServerPssKb` | {'int': 1663} |
| `playwrightWorkerPssKb` | {'int': 1663} |
| `sandHostPssKb` | {'int': 1663} |
| `sessionSyncPssKb` | {'int': 1663} |
| `storeFusePssKb` | {'int': 1663} |
| `supervisorPssKb` | {'int': 1663} |
| `systemdJournaldPssKb` | {'int': 1663} |
| `systemdOtherPssKb` | {'int': 1663} |
| `trustAnchorsPssKb` | {'int': 1663} |
| `uaGovernorPssKb` | {'int': 1663} |
| `unrecognizedNodeProcesses` | {'int': 1663} |
| `unrecognizedNodePssKb` | {'int': 1663} |
| `unrecognizedOtherPssKb` | {'int': 1663} |
| `webBotAuthPssKb` | {'int': 1663} |
| `websockifyPssKb` | {'int': 1663} |
| `windowRouterPssKb` | {'int': 1663} |
| `x11vncPssKb` | {'int': 1663} |
| `xfcePanelPssKb` | {'int': 1663} |
| `xfwm4PssKb` | {'int': 1663} |
| `xvfbPssKb` | {'int': 1663} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 328} |
| `kind` | {'str': 328} |
| `source` | {'str': 328} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1663 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
