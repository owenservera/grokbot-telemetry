# sandbox_telemetry_parse — 2026-12-28 19:06:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=320005 lines=465
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 206 |
| `process_role_sample` | 206 |
| `store_fuse_start` | 45 |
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
| `chromeBrowserPssKb` | {'int': 206} |
| `chromeGpuPssKb` | {'int': 206} |
| `chromeOtherPssKb` | {'int': 206} |
| `chromeProcesses` | {'int': 206} |
| `chromeProfiles` | {'int': 206} |
| `chromeRendererMaxPssKb` | {'int': 206} |
| `chromeRendererPssKb` | {'int': 206} |
| `chromeRenderers` | {'int': 206} |
| `chromeTabs` | {'int': 206} |
| `chromeTabsProbedProfiles` | {'int': 206} |
| `chromeUtilityPssKb` | {'int': 206} |
| `desktopPssKb` | {'int': 206} |
| `hostPssKb` | {'int': 206} |
| `initMode` | {'str': 206} |
| `kind` | {'str': 206} |
| `memAvailableKb` | {'int': 206} |
| `memTotalKb` | {'int': 206} |
| `memoryTuning` | {'bool': 206} |
| `otherPssKb` | {'int': 206} |
| `processes` | {'int': 206} |
| `pssFallbackProcesses` | {'int': 206} |
| `pssShmemKb` | {'int': 206} |
| `shmemKb` | {'int': 206} |
| `systemdProcesses` | {'int': 206} |
| `systemdPssKb` | {'int': 206} |
| `tmpfsDevShmKb` | {'int': 206} |
| `tmpfsOtherKb` | {'int': 206} |
| `tmpfsRunKb` | {'int': 206} |
| `tmpfsRunUserKb` | {'int': 206} |
| `tmpfsTailnetKb` | {'int': 206} |
| `tmpfsTotalUsedKb` | {'int': 206} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 206} |
| `boundedLogPssKb` | {'int': 206} |
| `boxNodeOtherPssKb` | {'int': 206} |
| `boxSystemPssKb` | {'int': 206} |
| `cookiePersistPssKb` | {'int': 206} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 206} |
| `desktopOtherPssKb` | {'int': 206} |
| `egressTunnelPssKb` | {'int': 206} |
| `execDaemonPrimaryPssKb` | {'int': 206} |
| `execDaemonWindowProcesses` | {'int': 206} |
| `execDaemonWindowPssKb` | {'int': 206} |
| `exitWatchPssKb` | {'int': 206} |
| `kind` | {'str': 206} |
| `memoryTuning` | {'bool': 206} |
| `memoryWatchPssKb` | {'int': 206} |
| `picomPssKb` | {'int': 206} |
| `playwrightServerPssKb` | {'int': 206} |
| `playwrightWorkerPssKb` | {'int': 206} |
| `sandHostPssKb` | {'int': 206} |
| `sessionSyncPssKb` | {'int': 206} |
| `storeFusePssKb` | {'int': 206} |
| `supervisorPssKb` | {'int': 206} |
| `systemdJournaldPssKb` | {'int': 206} |
| `systemdOtherPssKb` | {'int': 206} |
| `trustAnchorsPssKb` | {'int': 206} |
| `uaGovernorPssKb` | {'int': 206} |
| `unrecognizedNodeProcesses` | {'int': 206} |
| `unrecognizedNodePssKb` | {'int': 206} |
| `unrecognizedOtherPssKb` | {'int': 206} |
| `webBotAuthPssKb` | {'int': 206} |
| `websockifyPssKb` | {'int': 206} |
| `windowRouterPssKb` | {'int': 206} |
| `x11vncPssKb` | {'int': 206} |
| `xfcePanelPssKb` | {'int': 206} |
| `xfwm4PssKb` | {'int': 206} |
| `xvfbPssKb` | {'int': 206} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 45} |
| `kind` | {'str': 45} |
| `source` | {'str': 45} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=206 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
