# sandbox_telemetry_parse — 2026-12-30 12:08:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3062677 lines=4348
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1977 |
| `process_role_sample` | 1977 |
| `store_fuse_start` | 386 |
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
| `chromeBrowserPssKb` | {'int': 1977} |
| `chromeGpuPssKb` | {'int': 1977} |
| `chromeOtherPssKb` | {'int': 1977} |
| `chromeProcesses` | {'int': 1977} |
| `chromeProfiles` | {'int': 1977} |
| `chromeRendererMaxPssKb` | {'int': 1977} |
| `chromeRendererPssKb` | {'int': 1977} |
| `chromeRenderers` | {'int': 1977} |
| `chromeTabs` | {'int': 1977} |
| `chromeTabsProbedProfiles` | {'int': 1977} |
| `chromeUtilityPssKb` | {'int': 1977} |
| `desktopPssKb` | {'int': 1977} |
| `hostPssKb` | {'int': 1977} |
| `initMode` | {'str': 1977} |
| `kind` | {'str': 1977} |
| `memAvailableKb` | {'int': 1977} |
| `memTotalKb` | {'int': 1977} |
| `memoryTuning` | {'bool': 1977} |
| `otherPssKb` | {'int': 1977} |
| `processes` | {'int': 1977} |
| `pssFallbackProcesses` | {'int': 1977} |
| `pssShmemKb` | {'int': 1977} |
| `shmemKb` | {'int': 1977} |
| `systemdProcesses` | {'int': 1977} |
| `systemdPssKb` | {'int': 1977} |
| `tmpfsDevShmKb` | {'int': 1977} |
| `tmpfsOtherKb` | {'int': 1977} |
| `tmpfsRunKb` | {'int': 1977} |
| `tmpfsRunUserKb` | {'int': 1977} |
| `tmpfsTailnetKb` | {'int': 1977} |
| `tmpfsTotalUsedKb` | {'int': 1977} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1977} |
| `boundedLogPssKb` | {'int': 1977} |
| `boxNodeOtherPssKb` | {'int': 1977} |
| `boxSystemPssKb` | {'int': 1977} |
| `cookiePersistPssKb` | {'int': 1977} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1977} |
| `desktopOtherPssKb` | {'int': 1977} |
| `egressTunnelPssKb` | {'int': 1977} |
| `execDaemonPrimaryPssKb` | {'int': 1977} |
| `execDaemonWindowProcesses` | {'int': 1977} |
| `execDaemonWindowPssKb` | {'int': 1977} |
| `exitWatchPssKb` | {'int': 1977} |
| `kind` | {'str': 1977} |
| `memoryTuning` | {'bool': 1977} |
| `memoryWatchPssKb` | {'int': 1977} |
| `picomPssKb` | {'int': 1977} |
| `playwrightServerPssKb` | {'int': 1977} |
| `playwrightWorkerPssKb` | {'int': 1977} |
| `sandHostPssKb` | {'int': 1977} |
| `sessionSyncPssKb` | {'int': 1977} |
| `storeFusePssKb` | {'int': 1977} |
| `supervisorPssKb` | {'int': 1977} |
| `systemdJournaldPssKb` | {'int': 1977} |
| `systemdOtherPssKb` | {'int': 1977} |
| `trustAnchorsPssKb` | {'int': 1977} |
| `uaGovernorPssKb` | {'int': 1977} |
| `unrecognizedNodeProcesses` | {'int': 1977} |
| `unrecognizedNodePssKb` | {'int': 1977} |
| `unrecognizedOtherPssKb` | {'int': 1977} |
| `webBotAuthPssKb` | {'int': 1977} |
| `websockifyPssKb` | {'int': 1977} |
| `windowRouterPssKb` | {'int': 1977} |
| `x11vncPssKb` | {'int': 1977} |
| `xfcePanelPssKb` | {'int': 1977} |
| `xfwm4PssKb` | {'int': 1977} |
| `xvfbPssKb` | {'int': 1977} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 386} |
| `kind` | {'str': 386} |
| `source` | {'str': 386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1977 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
