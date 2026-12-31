# sandbox_telemetry_parse — 2026-12-31 10:19:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4500205 lines=6406
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2904 |
| `process_role_sample` | 2904 |
| `store_fuse_start` | 586 |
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
| `chromeBrowserPssKb` | {'int': 2904} |
| `chromeGpuPssKb` | {'int': 2904} |
| `chromeOtherPssKb` | {'int': 2904} |
| `chromeProcesses` | {'int': 2904} |
| `chromeProfiles` | {'int': 2904} |
| `chromeRendererMaxPssKb` | {'int': 2904} |
| `chromeRendererPssKb` | {'int': 2904} |
| `chromeRenderers` | {'int': 2904} |
| `chromeTabs` | {'int': 2904} |
| `chromeTabsProbedProfiles` | {'int': 2904} |
| `chromeUtilityPssKb` | {'int': 2904} |
| `desktopPssKb` | {'int': 2904} |
| `hostPssKb` | {'int': 2904} |
| `initMode` | {'str': 2904} |
| `kind` | {'str': 2904} |
| `memAvailableKb` | {'int': 2904} |
| `memTotalKb` | {'int': 2904} |
| `memoryTuning` | {'bool': 2904} |
| `otherPssKb` | {'int': 2904} |
| `processes` | {'int': 2904} |
| `pssFallbackProcesses` | {'int': 2904} |
| `pssShmemKb` | {'int': 2904} |
| `shmemKb` | {'int': 2904} |
| `systemdProcesses` | {'int': 2904} |
| `systemdPssKb` | {'int': 2904} |
| `tmpfsDevShmKb` | {'int': 2904} |
| `tmpfsOtherKb` | {'int': 2904} |
| `tmpfsRunKb` | {'int': 2904} |
| `tmpfsRunUserKb` | {'int': 2904} |
| `tmpfsTailnetKb` | {'int': 2904} |
| `tmpfsTotalUsedKb` | {'int': 2904} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2904} |
| `boundedLogPssKb` | {'int': 2904} |
| `boxNodeOtherPssKb` | {'int': 2904} |
| `boxSystemPssKb` | {'int': 2904} |
| `cookiePersistPssKb` | {'int': 2904} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2904} |
| `desktopOtherPssKb` | {'int': 2904} |
| `egressTunnelPssKb` | {'int': 2904} |
| `execDaemonPrimaryPssKb` | {'int': 2904} |
| `execDaemonWindowProcesses` | {'int': 2904} |
| `execDaemonWindowPssKb` | {'int': 2904} |
| `exitWatchPssKb` | {'int': 2904} |
| `kind` | {'str': 2904} |
| `memoryTuning` | {'bool': 2904} |
| `memoryWatchPssKb` | {'int': 2904} |
| `picomPssKb` | {'int': 2904} |
| `playwrightServerPssKb` | {'int': 2904} |
| `playwrightWorkerPssKb` | {'int': 2904} |
| `sandHostPssKb` | {'int': 2904} |
| `sessionSyncPssKb` | {'int': 2904} |
| `storeFusePssKb` | {'int': 2904} |
| `supervisorPssKb` | {'int': 2904} |
| `systemdJournaldPssKb` | {'int': 2904} |
| `systemdOtherPssKb` | {'int': 2904} |
| `trustAnchorsPssKb` | {'int': 2904} |
| `uaGovernorPssKb` | {'int': 2904} |
| `unrecognizedNodeProcesses` | {'int': 2904} |
| `unrecognizedNodePssKb` | {'int': 2904} |
| `unrecognizedOtherPssKb` | {'int': 2904} |
| `webBotAuthPssKb` | {'int': 2904} |
| `websockifyPssKb` | {'int': 2904} |
| `windowRouterPssKb` | {'int': 2904} |
| `x11vncPssKb` | {'int': 2904} |
| `xfcePanelPssKb` | {'int': 2904} |
| `xfwm4PssKb` | {'int': 2904} |
| `xvfbPssKb` | {'int': 2904} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 586} |
| `kind` | {'str': 586} |
| `source` | {'str': 586} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2904 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
