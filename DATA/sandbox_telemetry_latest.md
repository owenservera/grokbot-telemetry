# sandbox_telemetry_parse — 2026-12-30 02:06:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2395237 lines=3404
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1546 |
| `process_role_sample` | 1546 |
| `store_fuse_start` | 304 |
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
| `chromeBrowserPssKb` | {'int': 1546} |
| `chromeGpuPssKb` | {'int': 1546} |
| `chromeOtherPssKb` | {'int': 1546} |
| `chromeProcesses` | {'int': 1546} |
| `chromeProfiles` | {'int': 1546} |
| `chromeRendererMaxPssKb` | {'int': 1546} |
| `chromeRendererPssKb` | {'int': 1546} |
| `chromeRenderers` | {'int': 1546} |
| `chromeTabs` | {'int': 1546} |
| `chromeTabsProbedProfiles` | {'int': 1546} |
| `chromeUtilityPssKb` | {'int': 1546} |
| `desktopPssKb` | {'int': 1546} |
| `hostPssKb` | {'int': 1546} |
| `initMode` | {'str': 1546} |
| `kind` | {'str': 1546} |
| `memAvailableKb` | {'int': 1546} |
| `memTotalKb` | {'int': 1546} |
| `memoryTuning` | {'bool': 1546} |
| `otherPssKb` | {'int': 1546} |
| `processes` | {'int': 1546} |
| `pssFallbackProcesses` | {'int': 1546} |
| `pssShmemKb` | {'int': 1546} |
| `shmemKb` | {'int': 1546} |
| `systemdProcesses` | {'int': 1546} |
| `systemdPssKb` | {'int': 1546} |
| `tmpfsDevShmKb` | {'int': 1546} |
| `tmpfsOtherKb` | {'int': 1546} |
| `tmpfsRunKb` | {'int': 1546} |
| `tmpfsRunUserKb` | {'int': 1546} |
| `tmpfsTailnetKb` | {'int': 1546} |
| `tmpfsTotalUsedKb` | {'int': 1546} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1546} |
| `boundedLogPssKb` | {'int': 1546} |
| `boxNodeOtherPssKb` | {'int': 1546} |
| `boxSystemPssKb` | {'int': 1546} |
| `cookiePersistPssKb` | {'int': 1546} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1546} |
| `desktopOtherPssKb` | {'int': 1546} |
| `egressTunnelPssKb` | {'int': 1546} |
| `execDaemonPrimaryPssKb` | {'int': 1546} |
| `execDaemonWindowProcesses` | {'int': 1546} |
| `execDaemonWindowPssKb` | {'int': 1546} |
| `exitWatchPssKb` | {'int': 1546} |
| `kind` | {'str': 1546} |
| `memoryTuning` | {'bool': 1546} |
| `memoryWatchPssKb` | {'int': 1546} |
| `picomPssKb` | {'int': 1546} |
| `playwrightServerPssKb` | {'int': 1546} |
| `playwrightWorkerPssKb` | {'int': 1546} |
| `sandHostPssKb` | {'int': 1546} |
| `sessionSyncPssKb` | {'int': 1546} |
| `storeFusePssKb` | {'int': 1546} |
| `supervisorPssKb` | {'int': 1546} |
| `systemdJournaldPssKb` | {'int': 1546} |
| `systemdOtherPssKb` | {'int': 1546} |
| `trustAnchorsPssKb` | {'int': 1546} |
| `uaGovernorPssKb` | {'int': 1546} |
| `unrecognizedNodeProcesses` | {'int': 1546} |
| `unrecognizedNodePssKb` | {'int': 1546} |
| `unrecognizedOtherPssKb` | {'int': 1546} |
| `webBotAuthPssKb` | {'int': 1546} |
| `websockifyPssKb` | {'int': 1546} |
| `windowRouterPssKb` | {'int': 1546} |
| `x11vncPssKb` | {'int': 1546} |
| `xfcePanelPssKb` | {'int': 1546} |
| `xfwm4PssKb` | {'int': 1546} |
| `xvfbPssKb` | {'int': 1546} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 304} |
| `kind` | {'str': 304} |
| `source` | {'str': 304} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1546 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
