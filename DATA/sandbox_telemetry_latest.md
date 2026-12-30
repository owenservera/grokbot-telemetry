# sandbox_telemetry_parse — 2026-12-30 19:47:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3561798 lines=5061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2299 |
| `process_role_sample` | 2299 |
| `store_fuse_start` | 455 |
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
| `chromeBrowserPssKb` | {'int': 2299} |
| `chromeGpuPssKb` | {'int': 2299} |
| `chromeOtherPssKb` | {'int': 2299} |
| `chromeProcesses` | {'int': 2299} |
| `chromeProfiles` | {'int': 2299} |
| `chromeRendererMaxPssKb` | {'int': 2299} |
| `chromeRendererPssKb` | {'int': 2299} |
| `chromeRenderers` | {'int': 2299} |
| `chromeTabs` | {'int': 2299} |
| `chromeTabsProbedProfiles` | {'int': 2299} |
| `chromeUtilityPssKb` | {'int': 2299} |
| `desktopPssKb` | {'int': 2299} |
| `hostPssKb` | {'int': 2299} |
| `initMode` | {'str': 2299} |
| `kind` | {'str': 2299} |
| `memAvailableKb` | {'int': 2299} |
| `memTotalKb` | {'int': 2299} |
| `memoryTuning` | {'bool': 2299} |
| `otherPssKb` | {'int': 2299} |
| `processes` | {'int': 2299} |
| `pssFallbackProcesses` | {'int': 2299} |
| `pssShmemKb` | {'int': 2299} |
| `shmemKb` | {'int': 2299} |
| `systemdProcesses` | {'int': 2299} |
| `systemdPssKb` | {'int': 2299} |
| `tmpfsDevShmKb` | {'int': 2299} |
| `tmpfsOtherKb` | {'int': 2299} |
| `tmpfsRunKb` | {'int': 2299} |
| `tmpfsRunUserKb` | {'int': 2299} |
| `tmpfsTailnetKb` | {'int': 2299} |
| `tmpfsTotalUsedKb` | {'int': 2299} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2299} |
| `boundedLogPssKb` | {'int': 2299} |
| `boxNodeOtherPssKb` | {'int': 2299} |
| `boxSystemPssKb` | {'int': 2299} |
| `cookiePersistPssKb` | {'int': 2299} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2299} |
| `desktopOtherPssKb` | {'int': 2299} |
| `egressTunnelPssKb` | {'int': 2299} |
| `execDaemonPrimaryPssKb` | {'int': 2299} |
| `execDaemonWindowProcesses` | {'int': 2299} |
| `execDaemonWindowPssKb` | {'int': 2299} |
| `exitWatchPssKb` | {'int': 2299} |
| `kind` | {'str': 2299} |
| `memoryTuning` | {'bool': 2299} |
| `memoryWatchPssKb` | {'int': 2299} |
| `picomPssKb` | {'int': 2299} |
| `playwrightServerPssKb` | {'int': 2299} |
| `playwrightWorkerPssKb` | {'int': 2299} |
| `sandHostPssKb` | {'int': 2299} |
| `sessionSyncPssKb` | {'int': 2299} |
| `storeFusePssKb` | {'int': 2299} |
| `supervisorPssKb` | {'int': 2299} |
| `systemdJournaldPssKb` | {'int': 2299} |
| `systemdOtherPssKb` | {'int': 2299} |
| `trustAnchorsPssKb` | {'int': 2299} |
| `uaGovernorPssKb` | {'int': 2299} |
| `unrecognizedNodeProcesses` | {'int': 2299} |
| `unrecognizedNodePssKb` | {'int': 2299} |
| `unrecognizedOtherPssKb` | {'int': 2299} |
| `webBotAuthPssKb` | {'int': 2299} |
| `websockifyPssKb` | {'int': 2299} |
| `windowRouterPssKb` | {'int': 2299} |
| `x11vncPssKb` | {'int': 2299} |
| `xfcePanelPssKb` | {'int': 2299} |
| `xfwm4PssKb` | {'int': 2299} |
| `xvfbPssKb` | {'int': 2299} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 455} |
| `kind` | {'str': 455} |
| `source` | {'str': 455} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2299 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
