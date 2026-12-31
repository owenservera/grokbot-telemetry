# sandbox_telemetry_parse — 2026-12-31 08:20:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4377572 lines=6229
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2825 |
| `process_role_sample` | 2825 |
| `store_fuse_start` | 567 |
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
| `chromeBrowserPssKb` | {'int': 2825} |
| `chromeGpuPssKb` | {'int': 2825} |
| `chromeOtherPssKb` | {'int': 2825} |
| `chromeProcesses` | {'int': 2825} |
| `chromeProfiles` | {'int': 2825} |
| `chromeRendererMaxPssKb` | {'int': 2825} |
| `chromeRendererPssKb` | {'int': 2825} |
| `chromeRenderers` | {'int': 2825} |
| `chromeTabs` | {'int': 2825} |
| `chromeTabsProbedProfiles` | {'int': 2825} |
| `chromeUtilityPssKb` | {'int': 2825} |
| `desktopPssKb` | {'int': 2825} |
| `hostPssKb` | {'int': 2825} |
| `initMode` | {'str': 2825} |
| `kind` | {'str': 2825} |
| `memAvailableKb` | {'int': 2825} |
| `memTotalKb` | {'int': 2825} |
| `memoryTuning` | {'bool': 2825} |
| `otherPssKb` | {'int': 2825} |
| `processes` | {'int': 2825} |
| `pssFallbackProcesses` | {'int': 2825} |
| `pssShmemKb` | {'int': 2825} |
| `shmemKb` | {'int': 2825} |
| `systemdProcesses` | {'int': 2825} |
| `systemdPssKb` | {'int': 2825} |
| `tmpfsDevShmKb` | {'int': 2825} |
| `tmpfsOtherKb` | {'int': 2825} |
| `tmpfsRunKb` | {'int': 2825} |
| `tmpfsRunUserKb` | {'int': 2825} |
| `tmpfsTailnetKb` | {'int': 2825} |
| `tmpfsTotalUsedKb` | {'int': 2825} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2825} |
| `boundedLogPssKb` | {'int': 2825} |
| `boxNodeOtherPssKb` | {'int': 2825} |
| `boxSystemPssKb` | {'int': 2825} |
| `cookiePersistPssKb` | {'int': 2825} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2825} |
| `desktopOtherPssKb` | {'int': 2825} |
| `egressTunnelPssKb` | {'int': 2825} |
| `execDaemonPrimaryPssKb` | {'int': 2825} |
| `execDaemonWindowProcesses` | {'int': 2825} |
| `execDaemonWindowPssKb` | {'int': 2825} |
| `exitWatchPssKb` | {'int': 2825} |
| `kind` | {'str': 2825} |
| `memoryTuning` | {'bool': 2825} |
| `memoryWatchPssKb` | {'int': 2825} |
| `picomPssKb` | {'int': 2825} |
| `playwrightServerPssKb` | {'int': 2825} |
| `playwrightWorkerPssKb` | {'int': 2825} |
| `sandHostPssKb` | {'int': 2825} |
| `sessionSyncPssKb` | {'int': 2825} |
| `storeFusePssKb` | {'int': 2825} |
| `supervisorPssKb` | {'int': 2825} |
| `systemdJournaldPssKb` | {'int': 2825} |
| `systemdOtherPssKb` | {'int': 2825} |
| `trustAnchorsPssKb` | {'int': 2825} |
| `uaGovernorPssKb` | {'int': 2825} |
| `unrecognizedNodeProcesses` | {'int': 2825} |
| `unrecognizedNodePssKb` | {'int': 2825} |
| `unrecognizedOtherPssKb` | {'int': 2825} |
| `webBotAuthPssKb` | {'int': 2825} |
| `websockifyPssKb` | {'int': 2825} |
| `windowRouterPssKb` | {'int': 2825} |
| `x11vncPssKb` | {'int': 2825} |
| `xfcePanelPssKb` | {'int': 2825} |
| `xfwm4PssKb` | {'int': 2825} |
| `xvfbPssKb` | {'int': 2825} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2825 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
