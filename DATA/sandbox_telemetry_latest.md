# sandbox_telemetry_parse — 2026-12-28 16:58:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=177202 lines=257
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 114 |
| `process_role_sample` | 114 |
| `store_fuse_start` | 21 |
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
| `chromeBrowserPssKb` | {'int': 114} |
| `chromeGpuPssKb` | {'int': 114} |
| `chromeOtherPssKb` | {'int': 114} |
| `chromeProcesses` | {'int': 114} |
| `chromeProfiles` | {'int': 114} |
| `chromeRendererMaxPssKb` | {'int': 114} |
| `chromeRendererPssKb` | {'int': 114} |
| `chromeRenderers` | {'int': 114} |
| `chromeTabs` | {'int': 114} |
| `chromeTabsProbedProfiles` | {'int': 114} |
| `chromeUtilityPssKb` | {'int': 114} |
| `desktopPssKb` | {'int': 114} |
| `hostPssKb` | {'int': 114} |
| `initMode` | {'str': 114} |
| `kind` | {'str': 114} |
| `memAvailableKb` | {'int': 114} |
| `memTotalKb` | {'int': 114} |
| `memoryTuning` | {'bool': 114} |
| `otherPssKb` | {'int': 114} |
| `processes` | {'int': 114} |
| `pssFallbackProcesses` | {'int': 114} |
| `pssShmemKb` | {'int': 114} |
| `shmemKb` | {'int': 114} |
| `systemdProcesses` | {'int': 114} |
| `systemdPssKb` | {'int': 114} |
| `tmpfsDevShmKb` | {'int': 114} |
| `tmpfsOtherKb` | {'int': 114} |
| `tmpfsRunKb` | {'int': 114} |
| `tmpfsRunUserKb` | {'int': 114} |
| `tmpfsTailnetKb` | {'int': 114} |
| `tmpfsTotalUsedKb` | {'int': 114} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 114} |
| `boundedLogPssKb` | {'int': 114} |
| `boxNodeOtherPssKb` | {'int': 114} |
| `boxSystemPssKb` | {'int': 114} |
| `cookiePersistPssKb` | {'int': 114} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 114} |
| `desktopOtherPssKb` | {'int': 114} |
| `egressTunnelPssKb` | {'int': 114} |
| `execDaemonPrimaryPssKb` | {'int': 114} |
| `execDaemonWindowProcesses` | {'int': 114} |
| `execDaemonWindowPssKb` | {'int': 114} |
| `exitWatchPssKb` | {'int': 114} |
| `kind` | {'str': 114} |
| `memoryTuning` | {'bool': 114} |
| `memoryWatchPssKb` | {'int': 114} |
| `picomPssKb` | {'int': 114} |
| `playwrightServerPssKb` | {'int': 114} |
| `playwrightWorkerPssKb` | {'int': 114} |
| `sandHostPssKb` | {'int': 114} |
| `sessionSyncPssKb` | {'int': 114} |
| `storeFusePssKb` | {'int': 114} |
| `supervisorPssKb` | {'int': 114} |
| `systemdJournaldPssKb` | {'int': 114} |
| `systemdOtherPssKb` | {'int': 114} |
| `trustAnchorsPssKb` | {'int': 114} |
| `uaGovernorPssKb` | {'int': 114} |
| `unrecognizedNodeProcesses` | {'int': 114} |
| `unrecognizedNodePssKb` | {'int': 114} |
| `unrecognizedOtherPssKb` | {'int': 114} |
| `webBotAuthPssKb` | {'int': 114} |
| `websockifyPssKb` | {'int': 114} |
| `windowRouterPssKb` | {'int': 114} |
| `x11vncPssKb` | {'int': 114} |
| `xfcePanelPssKb` | {'int': 114} |
| `xfwm4PssKb` | {'int': 114} |
| `xvfbPssKb` | {'int': 114} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 21} |
| `kind` | {'str': 21} |
| `source` | {'str': 21} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=114 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
