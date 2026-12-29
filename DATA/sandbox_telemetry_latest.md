# sandbox_telemetry_parse — 2026-12-29 12:52:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1517348 lines=2162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 979 |
| `process_role_sample` | 979 |
| `store_fuse_start` | 196 |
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
| `chromeBrowserPssKb` | {'int': 979} |
| `chromeGpuPssKb` | {'int': 979} |
| `chromeOtherPssKb` | {'int': 979} |
| `chromeProcesses` | {'int': 979} |
| `chromeProfiles` | {'int': 979} |
| `chromeRendererMaxPssKb` | {'int': 979} |
| `chromeRendererPssKb` | {'int': 979} |
| `chromeRenderers` | {'int': 979} |
| `chromeTabs` | {'int': 979} |
| `chromeTabsProbedProfiles` | {'int': 979} |
| `chromeUtilityPssKb` | {'int': 979} |
| `desktopPssKb` | {'int': 979} |
| `hostPssKb` | {'int': 979} |
| `initMode` | {'str': 979} |
| `kind` | {'str': 979} |
| `memAvailableKb` | {'int': 979} |
| `memTotalKb` | {'int': 979} |
| `memoryTuning` | {'bool': 979} |
| `otherPssKb` | {'int': 979} |
| `processes` | {'int': 979} |
| `pssFallbackProcesses` | {'int': 979} |
| `pssShmemKb` | {'int': 979} |
| `shmemKb` | {'int': 979} |
| `systemdProcesses` | {'int': 979} |
| `systemdPssKb` | {'int': 979} |
| `tmpfsDevShmKb` | {'int': 979} |
| `tmpfsOtherKb` | {'int': 979} |
| `tmpfsRunKb` | {'int': 979} |
| `tmpfsRunUserKb` | {'int': 979} |
| `tmpfsTailnetKb` | {'int': 979} |
| `tmpfsTotalUsedKb` | {'int': 979} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 979} |
| `boundedLogPssKb` | {'int': 979} |
| `boxNodeOtherPssKb` | {'int': 979} |
| `boxSystemPssKb` | {'int': 979} |
| `cookiePersistPssKb` | {'int': 979} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 979} |
| `desktopOtherPssKb` | {'int': 979} |
| `egressTunnelPssKb` | {'int': 979} |
| `execDaemonPrimaryPssKb` | {'int': 979} |
| `execDaemonWindowProcesses` | {'int': 979} |
| `execDaemonWindowPssKb` | {'int': 979} |
| `exitWatchPssKb` | {'int': 979} |
| `kind` | {'str': 979} |
| `memoryTuning` | {'bool': 979} |
| `memoryWatchPssKb` | {'int': 979} |
| `picomPssKb` | {'int': 979} |
| `playwrightServerPssKb` | {'int': 979} |
| `playwrightWorkerPssKb` | {'int': 979} |
| `sandHostPssKb` | {'int': 979} |
| `sessionSyncPssKb` | {'int': 979} |
| `storeFusePssKb` | {'int': 979} |
| `supervisorPssKb` | {'int': 979} |
| `systemdJournaldPssKb` | {'int': 979} |
| `systemdOtherPssKb` | {'int': 979} |
| `trustAnchorsPssKb` | {'int': 979} |
| `uaGovernorPssKb` | {'int': 979} |
| `unrecognizedNodeProcesses` | {'int': 979} |
| `unrecognizedNodePssKb` | {'int': 979} |
| `unrecognizedOtherPssKb` | {'int': 979} |
| `webBotAuthPssKb` | {'int': 979} |
| `websockifyPssKb` | {'int': 979} |
| `windowRouterPssKb` | {'int': 979} |
| `x11vncPssKb` | {'int': 979} |
| `xfcePanelPssKb` | {'int': 979} |
| `xfwm4PssKb` | {'int': 979} |
| `xvfbPssKb` | {'int': 979} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 196} |
| `kind` | {'str': 196} |
| `source` | {'str': 196} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=979 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
