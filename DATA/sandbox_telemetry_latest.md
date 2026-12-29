# sandbox_telemetry_parse — 2026-12-29 13:51:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1571757 lines=2242
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1014 |
| `process_role_sample` | 1014 |
| `store_fuse_start` | 206 |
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
| `chromeBrowserPssKb` | {'int': 1014} |
| `chromeGpuPssKb` | {'int': 1014} |
| `chromeOtherPssKb` | {'int': 1014} |
| `chromeProcesses` | {'int': 1014} |
| `chromeProfiles` | {'int': 1014} |
| `chromeRendererMaxPssKb` | {'int': 1014} |
| `chromeRendererPssKb` | {'int': 1014} |
| `chromeRenderers` | {'int': 1014} |
| `chromeTabs` | {'int': 1014} |
| `chromeTabsProbedProfiles` | {'int': 1014} |
| `chromeUtilityPssKb` | {'int': 1014} |
| `desktopPssKb` | {'int': 1014} |
| `hostPssKb` | {'int': 1014} |
| `initMode` | {'str': 1014} |
| `kind` | {'str': 1014} |
| `memAvailableKb` | {'int': 1014} |
| `memTotalKb` | {'int': 1014} |
| `memoryTuning` | {'bool': 1014} |
| `otherPssKb` | {'int': 1014} |
| `processes` | {'int': 1014} |
| `pssFallbackProcesses` | {'int': 1014} |
| `pssShmemKb` | {'int': 1014} |
| `shmemKb` | {'int': 1014} |
| `systemdProcesses` | {'int': 1014} |
| `systemdPssKb` | {'int': 1014} |
| `tmpfsDevShmKb` | {'int': 1014} |
| `tmpfsOtherKb` | {'int': 1014} |
| `tmpfsRunKb` | {'int': 1014} |
| `tmpfsRunUserKb` | {'int': 1014} |
| `tmpfsTailnetKb` | {'int': 1014} |
| `tmpfsTotalUsedKb` | {'int': 1014} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1014} |
| `boundedLogPssKb` | {'int': 1014} |
| `boxNodeOtherPssKb` | {'int': 1014} |
| `boxSystemPssKb` | {'int': 1014} |
| `cookiePersistPssKb` | {'int': 1014} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1014} |
| `desktopOtherPssKb` | {'int': 1014} |
| `egressTunnelPssKb` | {'int': 1014} |
| `execDaemonPrimaryPssKb` | {'int': 1014} |
| `execDaemonWindowProcesses` | {'int': 1014} |
| `execDaemonWindowPssKb` | {'int': 1014} |
| `exitWatchPssKb` | {'int': 1014} |
| `kind` | {'str': 1014} |
| `memoryTuning` | {'bool': 1014} |
| `memoryWatchPssKb` | {'int': 1014} |
| `picomPssKb` | {'int': 1014} |
| `playwrightServerPssKb` | {'int': 1014} |
| `playwrightWorkerPssKb` | {'int': 1014} |
| `sandHostPssKb` | {'int': 1014} |
| `sessionSyncPssKb` | {'int': 1014} |
| `storeFusePssKb` | {'int': 1014} |
| `supervisorPssKb` | {'int': 1014} |
| `systemdJournaldPssKb` | {'int': 1014} |
| `systemdOtherPssKb` | {'int': 1014} |
| `trustAnchorsPssKb` | {'int': 1014} |
| `uaGovernorPssKb` | {'int': 1014} |
| `unrecognizedNodeProcesses` | {'int': 1014} |
| `unrecognizedNodePssKb` | {'int': 1014} |
| `unrecognizedOtherPssKb` | {'int': 1014} |
| `webBotAuthPssKb` | {'int': 1014} |
| `websockifyPssKb` | {'int': 1014} |
| `windowRouterPssKb` | {'int': 1014} |
| `x11vncPssKb` | {'int': 1014} |
| `xfcePanelPssKb` | {'int': 1014} |
| `xfwm4PssKb` | {'int': 1014} |
| `xvfbPssKb` | {'int': 1014} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 206} |
| `kind` | {'str': 206} |
| `source` | {'str': 206} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1014 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
