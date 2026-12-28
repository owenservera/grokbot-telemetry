# sandbox_telemetry_parse — 2026-12-28 19:16:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=330885 lines=481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 213 |
| `process_role_sample` | 213 |
| `store_fuse_start` | 47 |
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
| `chromeBrowserPssKb` | {'int': 213} |
| `chromeGpuPssKb` | {'int': 213} |
| `chromeOtherPssKb` | {'int': 213} |
| `chromeProcesses` | {'int': 213} |
| `chromeProfiles` | {'int': 213} |
| `chromeRendererMaxPssKb` | {'int': 213} |
| `chromeRendererPssKb` | {'int': 213} |
| `chromeRenderers` | {'int': 213} |
| `chromeTabs` | {'int': 213} |
| `chromeTabsProbedProfiles` | {'int': 213} |
| `chromeUtilityPssKb` | {'int': 213} |
| `desktopPssKb` | {'int': 213} |
| `hostPssKb` | {'int': 213} |
| `initMode` | {'str': 213} |
| `kind` | {'str': 213} |
| `memAvailableKb` | {'int': 213} |
| `memTotalKb` | {'int': 213} |
| `memoryTuning` | {'bool': 213} |
| `otherPssKb` | {'int': 213} |
| `processes` | {'int': 213} |
| `pssFallbackProcesses` | {'int': 213} |
| `pssShmemKb` | {'int': 213} |
| `shmemKb` | {'int': 213} |
| `systemdProcesses` | {'int': 213} |
| `systemdPssKb` | {'int': 213} |
| `tmpfsDevShmKb` | {'int': 213} |
| `tmpfsOtherKb` | {'int': 213} |
| `tmpfsRunKb` | {'int': 213} |
| `tmpfsRunUserKb` | {'int': 213} |
| `tmpfsTailnetKb` | {'int': 213} |
| `tmpfsTotalUsedKb` | {'int': 213} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 213} |
| `boundedLogPssKb` | {'int': 213} |
| `boxNodeOtherPssKb` | {'int': 213} |
| `boxSystemPssKb` | {'int': 213} |
| `cookiePersistPssKb` | {'int': 213} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 213} |
| `desktopOtherPssKb` | {'int': 213} |
| `egressTunnelPssKb` | {'int': 213} |
| `execDaemonPrimaryPssKb` | {'int': 213} |
| `execDaemonWindowProcesses` | {'int': 213} |
| `execDaemonWindowPssKb` | {'int': 213} |
| `exitWatchPssKb` | {'int': 213} |
| `kind` | {'str': 213} |
| `memoryTuning` | {'bool': 213} |
| `memoryWatchPssKb` | {'int': 213} |
| `picomPssKb` | {'int': 213} |
| `playwrightServerPssKb` | {'int': 213} |
| `playwrightWorkerPssKb` | {'int': 213} |
| `sandHostPssKb` | {'int': 213} |
| `sessionSyncPssKb` | {'int': 213} |
| `storeFusePssKb` | {'int': 213} |
| `supervisorPssKb` | {'int': 213} |
| `systemdJournaldPssKb` | {'int': 213} |
| `systemdOtherPssKb` | {'int': 213} |
| `trustAnchorsPssKb` | {'int': 213} |
| `uaGovernorPssKb` | {'int': 213} |
| `unrecognizedNodeProcesses` | {'int': 213} |
| `unrecognizedNodePssKb` | {'int': 213} |
| `unrecognizedOtherPssKb` | {'int': 213} |
| `webBotAuthPssKb` | {'int': 213} |
| `websockifyPssKb` | {'int': 213} |
| `windowRouterPssKb` | {'int': 213} |
| `x11vncPssKb` | {'int': 213} |
| `xfcePanelPssKb` | {'int': 213} |
| `xfwm4PssKb` | {'int': 213} |
| `xvfbPssKb` | {'int': 213} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 47} |
| `kind` | {'str': 47} |
| `source` | {'str': 47} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=213 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
