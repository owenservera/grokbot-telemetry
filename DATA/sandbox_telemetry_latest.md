# sandbox_telemetry_parse — 2026-12-29 23:09:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2199960 lines=3126
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1420 |
| `process_role_sample` | 1420 |
| `store_fuse_start` | 278 |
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
| `chromeBrowserPssKb` | {'int': 1420} |
| `chromeGpuPssKb` | {'int': 1420} |
| `chromeOtherPssKb` | {'int': 1420} |
| `chromeProcesses` | {'int': 1420} |
| `chromeProfiles` | {'int': 1420} |
| `chromeRendererMaxPssKb` | {'int': 1420} |
| `chromeRendererPssKb` | {'int': 1420} |
| `chromeRenderers` | {'int': 1420} |
| `chromeTabs` | {'int': 1420} |
| `chromeTabsProbedProfiles` | {'int': 1420} |
| `chromeUtilityPssKb` | {'int': 1420} |
| `desktopPssKb` | {'int': 1420} |
| `hostPssKb` | {'int': 1420} |
| `initMode` | {'str': 1420} |
| `kind` | {'str': 1420} |
| `memAvailableKb` | {'int': 1420} |
| `memTotalKb` | {'int': 1420} |
| `memoryTuning` | {'bool': 1420} |
| `otherPssKb` | {'int': 1420} |
| `processes` | {'int': 1420} |
| `pssFallbackProcesses` | {'int': 1420} |
| `pssShmemKb` | {'int': 1420} |
| `shmemKb` | {'int': 1420} |
| `systemdProcesses` | {'int': 1420} |
| `systemdPssKb` | {'int': 1420} |
| `tmpfsDevShmKb` | {'int': 1420} |
| `tmpfsOtherKb` | {'int': 1420} |
| `tmpfsRunKb` | {'int': 1420} |
| `tmpfsRunUserKb` | {'int': 1420} |
| `tmpfsTailnetKb` | {'int': 1420} |
| `tmpfsTotalUsedKb` | {'int': 1420} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1420} |
| `boundedLogPssKb` | {'int': 1420} |
| `boxNodeOtherPssKb` | {'int': 1420} |
| `boxSystemPssKb` | {'int': 1420} |
| `cookiePersistPssKb` | {'int': 1420} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1420} |
| `desktopOtherPssKb` | {'int': 1420} |
| `egressTunnelPssKb` | {'int': 1420} |
| `execDaemonPrimaryPssKb` | {'int': 1420} |
| `execDaemonWindowProcesses` | {'int': 1420} |
| `execDaemonWindowPssKb` | {'int': 1420} |
| `exitWatchPssKb` | {'int': 1420} |
| `kind` | {'str': 1420} |
| `memoryTuning` | {'bool': 1420} |
| `memoryWatchPssKb` | {'int': 1420} |
| `picomPssKb` | {'int': 1420} |
| `playwrightServerPssKb` | {'int': 1420} |
| `playwrightWorkerPssKb` | {'int': 1420} |
| `sandHostPssKb` | {'int': 1420} |
| `sessionSyncPssKb` | {'int': 1420} |
| `storeFusePssKb` | {'int': 1420} |
| `supervisorPssKb` | {'int': 1420} |
| `systemdJournaldPssKb` | {'int': 1420} |
| `systemdOtherPssKb` | {'int': 1420} |
| `trustAnchorsPssKb` | {'int': 1420} |
| `uaGovernorPssKb` | {'int': 1420} |
| `unrecognizedNodeProcesses` | {'int': 1420} |
| `unrecognizedNodePssKb` | {'int': 1420} |
| `unrecognizedOtherPssKb` | {'int': 1420} |
| `webBotAuthPssKb` | {'int': 1420} |
| `websockifyPssKb` | {'int': 1420} |
| `windowRouterPssKb` | {'int': 1420} |
| `x11vncPssKb` | {'int': 1420} |
| `xfcePanelPssKb` | {'int': 1420} |
| `xfwm4PssKb` | {'int': 1420} |
| `xvfbPssKb` | {'int': 1420} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 278} |
| `kind` | {'str': 278} |
| `source` | {'str': 278} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1420 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
