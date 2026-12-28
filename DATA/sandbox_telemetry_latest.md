# sandbox_telemetry_parse — 2026-12-28 20:44:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=431607 lines=624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 278 |
| `process_role_sample` | 278 |
| `store_fuse_start` | 60 |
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
| `chromeBrowserPssKb` | {'int': 278} |
| `chromeGpuPssKb` | {'int': 278} |
| `chromeOtherPssKb` | {'int': 278} |
| `chromeProcesses` | {'int': 278} |
| `chromeProfiles` | {'int': 278} |
| `chromeRendererMaxPssKb` | {'int': 278} |
| `chromeRendererPssKb` | {'int': 278} |
| `chromeRenderers` | {'int': 278} |
| `chromeTabs` | {'int': 278} |
| `chromeTabsProbedProfiles` | {'int': 278} |
| `chromeUtilityPssKb` | {'int': 278} |
| `desktopPssKb` | {'int': 278} |
| `hostPssKb` | {'int': 278} |
| `initMode` | {'str': 278} |
| `kind` | {'str': 278} |
| `memAvailableKb` | {'int': 278} |
| `memTotalKb` | {'int': 278} |
| `memoryTuning` | {'bool': 278} |
| `otherPssKb` | {'int': 278} |
| `processes` | {'int': 278} |
| `pssFallbackProcesses` | {'int': 278} |
| `pssShmemKb` | {'int': 278} |
| `shmemKb` | {'int': 278} |
| `systemdProcesses` | {'int': 278} |
| `systemdPssKb` | {'int': 278} |
| `tmpfsDevShmKb` | {'int': 278} |
| `tmpfsOtherKb` | {'int': 278} |
| `tmpfsRunKb` | {'int': 278} |
| `tmpfsRunUserKb` | {'int': 278} |
| `tmpfsTailnetKb` | {'int': 278} |
| `tmpfsTotalUsedKb` | {'int': 278} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 278} |
| `boundedLogPssKb` | {'int': 278} |
| `boxNodeOtherPssKb` | {'int': 278} |
| `boxSystemPssKb` | {'int': 278} |
| `cookiePersistPssKb` | {'int': 278} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 278} |
| `desktopOtherPssKb` | {'int': 278} |
| `egressTunnelPssKb` | {'int': 278} |
| `execDaemonPrimaryPssKb` | {'int': 278} |
| `execDaemonWindowProcesses` | {'int': 278} |
| `execDaemonWindowPssKb` | {'int': 278} |
| `exitWatchPssKb` | {'int': 278} |
| `kind` | {'str': 278} |
| `memoryTuning` | {'bool': 278} |
| `memoryWatchPssKb` | {'int': 278} |
| `picomPssKb` | {'int': 278} |
| `playwrightServerPssKb` | {'int': 278} |
| `playwrightWorkerPssKb` | {'int': 278} |
| `sandHostPssKb` | {'int': 278} |
| `sessionSyncPssKb` | {'int': 278} |
| `storeFusePssKb` | {'int': 278} |
| `supervisorPssKb` | {'int': 278} |
| `systemdJournaldPssKb` | {'int': 278} |
| `systemdOtherPssKb` | {'int': 278} |
| `trustAnchorsPssKb` | {'int': 278} |
| `uaGovernorPssKb` | {'int': 278} |
| `unrecognizedNodeProcesses` | {'int': 278} |
| `unrecognizedNodePssKb` | {'int': 278} |
| `unrecognizedOtherPssKb` | {'int': 278} |
| `webBotAuthPssKb` | {'int': 278} |
| `websockifyPssKb` | {'int': 278} |
| `windowRouterPssKb` | {'int': 278} |
| `x11vncPssKb` | {'int': 278} |
| `xfcePanelPssKb` | {'int': 278} |
| `xfwm4PssKb` | {'int': 278} |
| `xvfbPssKb` | {'int': 278} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 60} |
| `kind` | {'str': 60} |
| `source` | {'str': 60} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=278 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
