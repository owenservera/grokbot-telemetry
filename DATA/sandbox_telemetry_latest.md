# sandbox_telemetry_parse — 2026-12-30 14:01:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3197410 lines=4539
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2064 |
| `process_role_sample` | 2064 |
| `store_fuse_start` | 403 |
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
| `chromeBrowserPssKb` | {'int': 2064} |
| `chromeGpuPssKb` | {'int': 2064} |
| `chromeOtherPssKb` | {'int': 2064} |
| `chromeProcesses` | {'int': 2064} |
| `chromeProfiles` | {'int': 2064} |
| `chromeRendererMaxPssKb` | {'int': 2064} |
| `chromeRendererPssKb` | {'int': 2064} |
| `chromeRenderers` | {'int': 2064} |
| `chromeTabs` | {'int': 2064} |
| `chromeTabsProbedProfiles` | {'int': 2064} |
| `chromeUtilityPssKb` | {'int': 2064} |
| `desktopPssKb` | {'int': 2064} |
| `hostPssKb` | {'int': 2064} |
| `initMode` | {'str': 2064} |
| `kind` | {'str': 2064} |
| `memAvailableKb` | {'int': 2064} |
| `memTotalKb` | {'int': 2064} |
| `memoryTuning` | {'bool': 2064} |
| `otherPssKb` | {'int': 2064} |
| `processes` | {'int': 2064} |
| `pssFallbackProcesses` | {'int': 2064} |
| `pssShmemKb` | {'int': 2064} |
| `shmemKb` | {'int': 2064} |
| `systemdProcesses` | {'int': 2064} |
| `systemdPssKb` | {'int': 2064} |
| `tmpfsDevShmKb` | {'int': 2064} |
| `tmpfsOtherKb` | {'int': 2064} |
| `tmpfsRunKb` | {'int': 2064} |
| `tmpfsRunUserKb` | {'int': 2064} |
| `tmpfsTailnetKb` | {'int': 2064} |
| `tmpfsTotalUsedKb` | {'int': 2064} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2064} |
| `boundedLogPssKb` | {'int': 2064} |
| `boxNodeOtherPssKb` | {'int': 2064} |
| `boxSystemPssKb` | {'int': 2064} |
| `cookiePersistPssKb` | {'int': 2064} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2064} |
| `desktopOtherPssKb` | {'int': 2064} |
| `egressTunnelPssKb` | {'int': 2064} |
| `execDaemonPrimaryPssKb` | {'int': 2064} |
| `execDaemonWindowProcesses` | {'int': 2064} |
| `execDaemonWindowPssKb` | {'int': 2064} |
| `exitWatchPssKb` | {'int': 2064} |
| `kind` | {'str': 2064} |
| `memoryTuning` | {'bool': 2064} |
| `memoryWatchPssKb` | {'int': 2064} |
| `picomPssKb` | {'int': 2064} |
| `playwrightServerPssKb` | {'int': 2064} |
| `playwrightWorkerPssKb` | {'int': 2064} |
| `sandHostPssKb` | {'int': 2064} |
| `sessionSyncPssKb` | {'int': 2064} |
| `storeFusePssKb` | {'int': 2064} |
| `supervisorPssKb` | {'int': 2064} |
| `systemdJournaldPssKb` | {'int': 2064} |
| `systemdOtherPssKb` | {'int': 2064} |
| `trustAnchorsPssKb` | {'int': 2064} |
| `uaGovernorPssKb` | {'int': 2064} |
| `unrecognizedNodeProcesses` | {'int': 2064} |
| `unrecognizedNodePssKb` | {'int': 2064} |
| `unrecognizedOtherPssKb` | {'int': 2064} |
| `webBotAuthPssKb` | {'int': 2064} |
| `websockifyPssKb` | {'int': 2064} |
| `windowRouterPssKb` | {'int': 2064} |
| `x11vncPssKb` | {'int': 2064} |
| `xfcePanelPssKb` | {'int': 2064} |
| `xfwm4PssKb` | {'int': 2064} |
| `xvfbPssKb` | {'int': 2064} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 403} |
| `kind` | {'str': 403} |
| `source` | {'str': 403} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2064 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
