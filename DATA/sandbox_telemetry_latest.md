# sandbox_telemetry_parse — 2026-12-29 23:23:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2217002 lines=3150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1431 |
| `process_role_sample` | 1431 |
| `store_fuse_start` | 280 |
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
| `chromeBrowserPssKb` | {'int': 1431} |
| `chromeGpuPssKb` | {'int': 1431} |
| `chromeOtherPssKb` | {'int': 1431} |
| `chromeProcesses` | {'int': 1431} |
| `chromeProfiles` | {'int': 1431} |
| `chromeRendererMaxPssKb` | {'int': 1431} |
| `chromeRendererPssKb` | {'int': 1431} |
| `chromeRenderers` | {'int': 1431} |
| `chromeTabs` | {'int': 1431} |
| `chromeTabsProbedProfiles` | {'int': 1431} |
| `chromeUtilityPssKb` | {'int': 1431} |
| `desktopPssKb` | {'int': 1431} |
| `hostPssKb` | {'int': 1431} |
| `initMode` | {'str': 1431} |
| `kind` | {'str': 1431} |
| `memAvailableKb` | {'int': 1431} |
| `memTotalKb` | {'int': 1431} |
| `memoryTuning` | {'bool': 1431} |
| `otherPssKb` | {'int': 1431} |
| `processes` | {'int': 1431} |
| `pssFallbackProcesses` | {'int': 1431} |
| `pssShmemKb` | {'int': 1431} |
| `shmemKb` | {'int': 1431} |
| `systemdProcesses` | {'int': 1431} |
| `systemdPssKb` | {'int': 1431} |
| `tmpfsDevShmKb` | {'int': 1431} |
| `tmpfsOtherKb` | {'int': 1431} |
| `tmpfsRunKb` | {'int': 1431} |
| `tmpfsRunUserKb` | {'int': 1431} |
| `tmpfsTailnetKb` | {'int': 1431} |
| `tmpfsTotalUsedKb` | {'int': 1431} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1431} |
| `boundedLogPssKb` | {'int': 1431} |
| `boxNodeOtherPssKb` | {'int': 1431} |
| `boxSystemPssKb` | {'int': 1431} |
| `cookiePersistPssKb` | {'int': 1431} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1431} |
| `desktopOtherPssKb` | {'int': 1431} |
| `egressTunnelPssKb` | {'int': 1431} |
| `execDaemonPrimaryPssKb` | {'int': 1431} |
| `execDaemonWindowProcesses` | {'int': 1431} |
| `execDaemonWindowPssKb` | {'int': 1431} |
| `exitWatchPssKb` | {'int': 1431} |
| `kind` | {'str': 1431} |
| `memoryTuning` | {'bool': 1431} |
| `memoryWatchPssKb` | {'int': 1431} |
| `picomPssKb` | {'int': 1431} |
| `playwrightServerPssKb` | {'int': 1431} |
| `playwrightWorkerPssKb` | {'int': 1431} |
| `sandHostPssKb` | {'int': 1431} |
| `sessionSyncPssKb` | {'int': 1431} |
| `storeFusePssKb` | {'int': 1431} |
| `supervisorPssKb` | {'int': 1431} |
| `systemdJournaldPssKb` | {'int': 1431} |
| `systemdOtherPssKb` | {'int': 1431} |
| `trustAnchorsPssKb` | {'int': 1431} |
| `uaGovernorPssKb` | {'int': 1431} |
| `unrecognizedNodeProcesses` | {'int': 1431} |
| `unrecognizedNodePssKb` | {'int': 1431} |
| `unrecognizedOtherPssKb` | {'int': 1431} |
| `webBotAuthPssKb` | {'int': 1431} |
| `websockifyPssKb` | {'int': 1431} |
| `windowRouterPssKb` | {'int': 1431} |
| `x11vncPssKb` | {'int': 1431} |
| `xfcePanelPssKb` | {'int': 1431} |
| `xfwm4PssKb` | {'int': 1431} |
| `xvfbPssKb` | {'int': 1431} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 280} |
| `kind` | {'str': 280} |
| `source` | {'str': 280} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1431 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
