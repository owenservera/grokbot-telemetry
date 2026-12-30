# sandbox_telemetry_parse — 2026-12-30 01:37:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2362641 lines=3357
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1525 |
| `process_role_sample` | 1525 |
| `store_fuse_start` | 299 |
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
| `chromeBrowserPssKb` | {'int': 1525} |
| `chromeGpuPssKb` | {'int': 1525} |
| `chromeOtherPssKb` | {'int': 1525} |
| `chromeProcesses` | {'int': 1525} |
| `chromeProfiles` | {'int': 1525} |
| `chromeRendererMaxPssKb` | {'int': 1525} |
| `chromeRendererPssKb` | {'int': 1525} |
| `chromeRenderers` | {'int': 1525} |
| `chromeTabs` | {'int': 1525} |
| `chromeTabsProbedProfiles` | {'int': 1525} |
| `chromeUtilityPssKb` | {'int': 1525} |
| `desktopPssKb` | {'int': 1525} |
| `hostPssKb` | {'int': 1525} |
| `initMode` | {'str': 1525} |
| `kind` | {'str': 1525} |
| `memAvailableKb` | {'int': 1525} |
| `memTotalKb` | {'int': 1525} |
| `memoryTuning` | {'bool': 1525} |
| `otherPssKb` | {'int': 1525} |
| `processes` | {'int': 1525} |
| `pssFallbackProcesses` | {'int': 1525} |
| `pssShmemKb` | {'int': 1525} |
| `shmemKb` | {'int': 1525} |
| `systemdProcesses` | {'int': 1525} |
| `systemdPssKb` | {'int': 1525} |
| `tmpfsDevShmKb` | {'int': 1525} |
| `tmpfsOtherKb` | {'int': 1525} |
| `tmpfsRunKb` | {'int': 1525} |
| `tmpfsRunUserKb` | {'int': 1525} |
| `tmpfsTailnetKb` | {'int': 1525} |
| `tmpfsTotalUsedKb` | {'int': 1525} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1525} |
| `boundedLogPssKb` | {'int': 1525} |
| `boxNodeOtherPssKb` | {'int': 1525} |
| `boxSystemPssKb` | {'int': 1525} |
| `cookiePersistPssKb` | {'int': 1525} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1525} |
| `desktopOtherPssKb` | {'int': 1525} |
| `egressTunnelPssKb` | {'int': 1525} |
| `execDaemonPrimaryPssKb` | {'int': 1525} |
| `execDaemonWindowProcesses` | {'int': 1525} |
| `execDaemonWindowPssKb` | {'int': 1525} |
| `exitWatchPssKb` | {'int': 1525} |
| `kind` | {'str': 1525} |
| `memoryTuning` | {'bool': 1525} |
| `memoryWatchPssKb` | {'int': 1525} |
| `picomPssKb` | {'int': 1525} |
| `playwrightServerPssKb` | {'int': 1525} |
| `playwrightWorkerPssKb` | {'int': 1525} |
| `sandHostPssKb` | {'int': 1525} |
| `sessionSyncPssKb` | {'int': 1525} |
| `storeFusePssKb` | {'int': 1525} |
| `supervisorPssKb` | {'int': 1525} |
| `systemdJournaldPssKb` | {'int': 1525} |
| `systemdOtherPssKb` | {'int': 1525} |
| `trustAnchorsPssKb` | {'int': 1525} |
| `uaGovernorPssKb` | {'int': 1525} |
| `unrecognizedNodeProcesses` | {'int': 1525} |
| `unrecognizedNodePssKb` | {'int': 1525} |
| `unrecognizedOtherPssKb` | {'int': 1525} |
| `webBotAuthPssKb` | {'int': 1525} |
| `websockifyPssKb` | {'int': 1525} |
| `windowRouterPssKb` | {'int': 1525} |
| `x11vncPssKb` | {'int': 1525} |
| `xfcePanelPssKb` | {'int': 1525} |
| `xfwm4PssKb` | {'int': 1525} |
| `xvfbPssKb` | {'int': 1525} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 299} |
| `kind` | {'str': 299} |
| `source` | {'str': 299} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1525 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
