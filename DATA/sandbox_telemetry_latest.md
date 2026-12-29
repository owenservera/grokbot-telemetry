# sandbox_telemetry_parse — 2026-12-29 16:14:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1726685 lines=2464
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1114 |
| `process_role_sample` | 1114 |
| `store_fuse_start` | 228 |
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
| `chromeBrowserPssKb` | {'int': 1114} |
| `chromeGpuPssKb` | {'int': 1114} |
| `chromeOtherPssKb` | {'int': 1114} |
| `chromeProcesses` | {'int': 1114} |
| `chromeProfiles` | {'int': 1114} |
| `chromeRendererMaxPssKb` | {'int': 1114} |
| `chromeRendererPssKb` | {'int': 1114} |
| `chromeRenderers` | {'int': 1114} |
| `chromeTabs` | {'int': 1114} |
| `chromeTabsProbedProfiles` | {'int': 1114} |
| `chromeUtilityPssKb` | {'int': 1114} |
| `desktopPssKb` | {'int': 1114} |
| `hostPssKb` | {'int': 1114} |
| `initMode` | {'str': 1114} |
| `kind` | {'str': 1114} |
| `memAvailableKb` | {'int': 1114} |
| `memTotalKb` | {'int': 1114} |
| `memoryTuning` | {'bool': 1114} |
| `otherPssKb` | {'int': 1114} |
| `processes` | {'int': 1114} |
| `pssFallbackProcesses` | {'int': 1114} |
| `pssShmemKb` | {'int': 1114} |
| `shmemKb` | {'int': 1114} |
| `systemdProcesses` | {'int': 1114} |
| `systemdPssKb` | {'int': 1114} |
| `tmpfsDevShmKb` | {'int': 1114} |
| `tmpfsOtherKb` | {'int': 1114} |
| `tmpfsRunKb` | {'int': 1114} |
| `tmpfsRunUserKb` | {'int': 1114} |
| `tmpfsTailnetKb` | {'int': 1114} |
| `tmpfsTotalUsedKb` | {'int': 1114} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1114} |
| `boundedLogPssKb` | {'int': 1114} |
| `boxNodeOtherPssKb` | {'int': 1114} |
| `boxSystemPssKb` | {'int': 1114} |
| `cookiePersistPssKb` | {'int': 1114} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1114} |
| `desktopOtherPssKb` | {'int': 1114} |
| `egressTunnelPssKb` | {'int': 1114} |
| `execDaemonPrimaryPssKb` | {'int': 1114} |
| `execDaemonWindowProcesses` | {'int': 1114} |
| `execDaemonWindowPssKb` | {'int': 1114} |
| `exitWatchPssKb` | {'int': 1114} |
| `kind` | {'str': 1114} |
| `memoryTuning` | {'bool': 1114} |
| `memoryWatchPssKb` | {'int': 1114} |
| `picomPssKb` | {'int': 1114} |
| `playwrightServerPssKb` | {'int': 1114} |
| `playwrightWorkerPssKb` | {'int': 1114} |
| `sandHostPssKb` | {'int': 1114} |
| `sessionSyncPssKb` | {'int': 1114} |
| `storeFusePssKb` | {'int': 1114} |
| `supervisorPssKb` | {'int': 1114} |
| `systemdJournaldPssKb` | {'int': 1114} |
| `systemdOtherPssKb` | {'int': 1114} |
| `trustAnchorsPssKb` | {'int': 1114} |
| `uaGovernorPssKb` | {'int': 1114} |
| `unrecognizedNodeProcesses` | {'int': 1114} |
| `unrecognizedNodePssKb` | {'int': 1114} |
| `unrecognizedOtherPssKb` | {'int': 1114} |
| `webBotAuthPssKb` | {'int': 1114} |
| `websockifyPssKb` | {'int': 1114} |
| `windowRouterPssKb` | {'int': 1114} |
| `x11vncPssKb` | {'int': 1114} |
| `xfcePanelPssKb` | {'int': 1114} |
| `xfwm4PssKb` | {'int': 1114} |
| `xvfbPssKb` | {'int': 1114} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 228} |
| `kind` | {'str': 228} |
| `source` | {'str': 228} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1114 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
