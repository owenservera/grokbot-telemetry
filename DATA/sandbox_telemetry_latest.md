# sandbox_telemetry_parse — 2026-12-29 18:10:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1865690 lines=2656
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1204 |
| `process_role_sample` | 1204 |
| `store_fuse_start` | 240 |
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
| `chromeBrowserPssKb` | {'int': 1204} |
| `chromeGpuPssKb` | {'int': 1204} |
| `chromeOtherPssKb` | {'int': 1204} |
| `chromeProcesses` | {'int': 1204} |
| `chromeProfiles` | {'int': 1204} |
| `chromeRendererMaxPssKb` | {'int': 1204} |
| `chromeRendererPssKb` | {'int': 1204} |
| `chromeRenderers` | {'int': 1204} |
| `chromeTabs` | {'int': 1204} |
| `chromeTabsProbedProfiles` | {'int': 1204} |
| `chromeUtilityPssKb` | {'int': 1204} |
| `desktopPssKb` | {'int': 1204} |
| `hostPssKb` | {'int': 1204} |
| `initMode` | {'str': 1204} |
| `kind` | {'str': 1204} |
| `memAvailableKb` | {'int': 1204} |
| `memTotalKb` | {'int': 1204} |
| `memoryTuning` | {'bool': 1204} |
| `otherPssKb` | {'int': 1204} |
| `processes` | {'int': 1204} |
| `pssFallbackProcesses` | {'int': 1204} |
| `pssShmemKb` | {'int': 1204} |
| `shmemKb` | {'int': 1204} |
| `systemdProcesses` | {'int': 1204} |
| `systemdPssKb` | {'int': 1204} |
| `tmpfsDevShmKb` | {'int': 1204} |
| `tmpfsOtherKb` | {'int': 1204} |
| `tmpfsRunKb` | {'int': 1204} |
| `tmpfsRunUserKb` | {'int': 1204} |
| `tmpfsTailnetKb` | {'int': 1204} |
| `tmpfsTotalUsedKb` | {'int': 1204} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1204} |
| `boundedLogPssKb` | {'int': 1204} |
| `boxNodeOtherPssKb` | {'int': 1204} |
| `boxSystemPssKb` | {'int': 1204} |
| `cookiePersistPssKb` | {'int': 1204} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1204} |
| `desktopOtherPssKb` | {'int': 1204} |
| `egressTunnelPssKb` | {'int': 1204} |
| `execDaemonPrimaryPssKb` | {'int': 1204} |
| `execDaemonWindowProcesses` | {'int': 1204} |
| `execDaemonWindowPssKb` | {'int': 1204} |
| `exitWatchPssKb` | {'int': 1204} |
| `kind` | {'str': 1204} |
| `memoryTuning` | {'bool': 1204} |
| `memoryWatchPssKb` | {'int': 1204} |
| `picomPssKb` | {'int': 1204} |
| `playwrightServerPssKb` | {'int': 1204} |
| `playwrightWorkerPssKb` | {'int': 1204} |
| `sandHostPssKb` | {'int': 1204} |
| `sessionSyncPssKb` | {'int': 1204} |
| `storeFusePssKb` | {'int': 1204} |
| `supervisorPssKb` | {'int': 1204} |
| `systemdJournaldPssKb` | {'int': 1204} |
| `systemdOtherPssKb` | {'int': 1204} |
| `trustAnchorsPssKb` | {'int': 1204} |
| `uaGovernorPssKb` | {'int': 1204} |
| `unrecognizedNodeProcesses` | {'int': 1204} |
| `unrecognizedNodePssKb` | {'int': 1204} |
| `unrecognizedOtherPssKb` | {'int': 1204} |
| `webBotAuthPssKb` | {'int': 1204} |
| `websockifyPssKb` | {'int': 1204} |
| `windowRouterPssKb` | {'int': 1204} |
| `x11vncPssKb` | {'int': 1204} |
| `xfcePanelPssKb` | {'int': 1204} |
| `xfwm4PssKb` | {'int': 1204} |
| `xvfbPssKb` | {'int': 1204} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 240} |
| `kind` | {'str': 240} |
| `source` | {'str': 240} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1204 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
