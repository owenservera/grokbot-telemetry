# sandbox_telemetry_parse — 2026-12-31 22:03:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5251554 lines=7492
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3388 |
| `process_role_sample` | 3388 |
| `store_fuse_start` | 704 |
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
| `chromeBrowserPssKb` | {'int': 3388} |
| `chromeGpuPssKb` | {'int': 3388} |
| `chromeOtherPssKb` | {'int': 3388} |
| `chromeProcesses` | {'int': 3388} |
| `chromeProfiles` | {'int': 3388} |
| `chromeRendererMaxPssKb` | {'int': 3388} |
| `chromeRendererPssKb` | {'int': 3388} |
| `chromeRenderers` | {'int': 3388} |
| `chromeTabs` | {'int': 3388} |
| `chromeTabsProbedProfiles` | {'int': 3388} |
| `chromeUtilityPssKb` | {'int': 3388} |
| `desktopPssKb` | {'int': 3388} |
| `hostPssKb` | {'int': 3388} |
| `initMode` | {'str': 3388} |
| `kind` | {'str': 3388} |
| `memAvailableKb` | {'int': 3388} |
| `memTotalKb` | {'int': 3388} |
| `memoryTuning` | {'bool': 3388} |
| `otherPssKb` | {'int': 3388} |
| `processes` | {'int': 3388} |
| `pssFallbackProcesses` | {'int': 3388} |
| `pssShmemKb` | {'int': 3388} |
| `shmemKb` | {'int': 3388} |
| `systemdProcesses` | {'int': 3388} |
| `systemdPssKb` | {'int': 3388} |
| `tmpfsDevShmKb` | {'int': 3388} |
| `tmpfsOtherKb` | {'int': 3388} |
| `tmpfsRunKb` | {'int': 3388} |
| `tmpfsRunUserKb` | {'int': 3388} |
| `tmpfsTailnetKb` | {'int': 3388} |
| `tmpfsTotalUsedKb` | {'int': 3388} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3388} |
| `boundedLogPssKb` | {'int': 3388} |
| `boxNodeOtherPssKb` | {'int': 3388} |
| `boxSystemPssKb` | {'int': 3388} |
| `cookiePersistPssKb` | {'int': 3388} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3388} |
| `desktopOtherPssKb` | {'int': 3388} |
| `egressTunnelPssKb` | {'int': 3388} |
| `execDaemonPrimaryPssKb` | {'int': 3388} |
| `execDaemonWindowProcesses` | {'int': 3388} |
| `execDaemonWindowPssKb` | {'int': 3388} |
| `exitWatchPssKb` | {'int': 3388} |
| `kind` | {'str': 3388} |
| `memoryTuning` | {'bool': 3388} |
| `memoryWatchPssKb` | {'int': 3388} |
| `picomPssKb` | {'int': 3388} |
| `playwrightServerPssKb` | {'int': 3388} |
| `playwrightWorkerPssKb` | {'int': 3388} |
| `sandHostPssKb` | {'int': 3388} |
| `sessionSyncPssKb` | {'int': 3388} |
| `storeFusePssKb` | {'int': 3388} |
| `supervisorPssKb` | {'int': 3388} |
| `systemdJournaldPssKb` | {'int': 3388} |
| `systemdOtherPssKb` | {'int': 3388} |
| `trustAnchorsPssKb` | {'int': 3388} |
| `uaGovernorPssKb` | {'int': 3388} |
| `unrecognizedNodeProcesses` | {'int': 3388} |
| `unrecognizedNodePssKb` | {'int': 3388} |
| `unrecognizedOtherPssKb` | {'int': 3388} |
| `webBotAuthPssKb` | {'int': 3388} |
| `websockifyPssKb` | {'int': 3388} |
| `windowRouterPssKb` | {'int': 3388} |
| `x11vncPssKb` | {'int': 3388} |
| `xfcePanelPssKb` | {'int': 3388} |
| `xfwm4PssKb` | {'int': 3388} |
| `xvfbPssKb` | {'int': 3388} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3388 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
