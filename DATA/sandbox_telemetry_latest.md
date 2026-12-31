# sandbox_telemetry_parse — 2026-12-31 17:27:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4973354 lines=7086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3209 |
| `process_role_sample` | 3209 |
| `store_fuse_start` | 656 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3209} |
| `chromeGpuPssKb` | {'int': 3209} |
| `chromeOtherPssKb` | {'int': 3209} |
| `chromeProcesses` | {'int': 3209} |
| `chromeProfiles` | {'int': 3209} |
| `chromeRendererMaxPssKb` | {'int': 3209} |
| `chromeRendererPssKb` | {'int': 3209} |
| `chromeRenderers` | {'int': 3209} |
| `chromeTabs` | {'int': 3209} |
| `chromeTabsProbedProfiles` | {'int': 3209} |
| `chromeUtilityPssKb` | {'int': 3209} |
| `desktopPssKb` | {'int': 3209} |
| `hostPssKb` | {'int': 3209} |
| `initMode` | {'str': 3209} |
| `kind` | {'str': 3209} |
| `memAvailableKb` | {'int': 3209} |
| `memTotalKb` | {'int': 3209} |
| `memoryTuning` | {'bool': 3209} |
| `otherPssKb` | {'int': 3209} |
| `processes` | {'int': 3209} |
| `pssFallbackProcesses` | {'int': 3209} |
| `pssShmemKb` | {'int': 3209} |
| `shmemKb` | {'int': 3209} |
| `systemdProcesses` | {'int': 3209} |
| `systemdPssKb` | {'int': 3209} |
| `tmpfsDevShmKb` | {'int': 3209} |
| `tmpfsOtherKb` | {'int': 3209} |
| `tmpfsRunKb` | {'int': 3209} |
| `tmpfsRunUserKb` | {'int': 3209} |
| `tmpfsTailnetKb` | {'int': 3209} |
| `tmpfsTotalUsedKb` | {'int': 3209} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3209} |
| `boundedLogPssKb` | {'int': 3209} |
| `boxNodeOtherPssKb` | {'int': 3209} |
| `boxSystemPssKb` | {'int': 3209} |
| `cookiePersistPssKb` | {'int': 3209} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3209} |
| `desktopOtherPssKb` | {'int': 3209} |
| `egressTunnelPssKb` | {'int': 3209} |
| `execDaemonPrimaryPssKb` | {'int': 3209} |
| `execDaemonWindowProcesses` | {'int': 3209} |
| `execDaemonWindowPssKb` | {'int': 3209} |
| `exitWatchPssKb` | {'int': 3209} |
| `kind` | {'str': 3209} |
| `memoryTuning` | {'bool': 3209} |
| `memoryWatchPssKb` | {'int': 3209} |
| `picomPssKb` | {'int': 3209} |
| `playwrightServerPssKb` | {'int': 3209} |
| `playwrightWorkerPssKb` | {'int': 3209} |
| `sandHostPssKb` | {'int': 3209} |
| `sessionSyncPssKb` | {'int': 3209} |
| `storeFusePssKb` | {'int': 3209} |
| `supervisorPssKb` | {'int': 3209} |
| `systemdJournaldPssKb` | {'int': 3209} |
| `systemdOtherPssKb` | {'int': 3209} |
| `trustAnchorsPssKb` | {'int': 3209} |
| `uaGovernorPssKb` | {'int': 3209} |
| `unrecognizedNodeProcesses` | {'int': 3209} |
| `unrecognizedNodePssKb` | {'int': 3209} |
| `unrecognizedOtherPssKb` | {'int': 3209} |
| `webBotAuthPssKb` | {'int': 3209} |
| `websockifyPssKb` | {'int': 3209} |
| `windowRouterPssKb` | {'int': 3209} |
| `x11vncPssKb` | {'int': 3209} |
| `xfcePanelPssKb` | {'int': 3209} |
| `xfwm4PssKb` | {'int': 3209} |
| `xvfbPssKb` | {'int': 3209} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 656} |
| `kind` | {'str': 656} |
| `source` | {'str': 656} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3209 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
