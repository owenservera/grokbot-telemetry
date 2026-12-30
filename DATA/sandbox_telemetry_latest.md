# sandbox_telemetry_parse — 2026-12-30 23:23:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3810005 lines=5416
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2459 |
| `process_role_sample` | 2459 |
| `store_fuse_start` | 486 |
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
| `chromeBrowserPssKb` | {'int': 2459} |
| `chromeGpuPssKb` | {'int': 2459} |
| `chromeOtherPssKb` | {'int': 2459} |
| `chromeProcesses` | {'int': 2459} |
| `chromeProfiles` | {'int': 2459} |
| `chromeRendererMaxPssKb` | {'int': 2459} |
| `chromeRendererPssKb` | {'int': 2459} |
| `chromeRenderers` | {'int': 2459} |
| `chromeTabs` | {'int': 2459} |
| `chromeTabsProbedProfiles` | {'int': 2459} |
| `chromeUtilityPssKb` | {'int': 2459} |
| `desktopPssKb` | {'int': 2459} |
| `hostPssKb` | {'int': 2459} |
| `initMode` | {'str': 2459} |
| `kind` | {'str': 2459} |
| `memAvailableKb` | {'int': 2459} |
| `memTotalKb` | {'int': 2459} |
| `memoryTuning` | {'bool': 2459} |
| `otherPssKb` | {'int': 2459} |
| `processes` | {'int': 2459} |
| `pssFallbackProcesses` | {'int': 2459} |
| `pssShmemKb` | {'int': 2459} |
| `shmemKb` | {'int': 2459} |
| `systemdProcesses` | {'int': 2459} |
| `systemdPssKb` | {'int': 2459} |
| `tmpfsDevShmKb` | {'int': 2459} |
| `tmpfsOtherKb` | {'int': 2459} |
| `tmpfsRunKb` | {'int': 2459} |
| `tmpfsRunUserKb` | {'int': 2459} |
| `tmpfsTailnetKb` | {'int': 2459} |
| `tmpfsTotalUsedKb` | {'int': 2459} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2459} |
| `boundedLogPssKb` | {'int': 2459} |
| `boxNodeOtherPssKb` | {'int': 2459} |
| `boxSystemPssKb` | {'int': 2459} |
| `cookiePersistPssKb` | {'int': 2459} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2459} |
| `desktopOtherPssKb` | {'int': 2459} |
| `egressTunnelPssKb` | {'int': 2459} |
| `execDaemonPrimaryPssKb` | {'int': 2459} |
| `execDaemonWindowProcesses` | {'int': 2459} |
| `execDaemonWindowPssKb` | {'int': 2459} |
| `exitWatchPssKb` | {'int': 2459} |
| `kind` | {'str': 2459} |
| `memoryTuning` | {'bool': 2459} |
| `memoryWatchPssKb` | {'int': 2459} |
| `picomPssKb` | {'int': 2459} |
| `playwrightServerPssKb` | {'int': 2459} |
| `playwrightWorkerPssKb` | {'int': 2459} |
| `sandHostPssKb` | {'int': 2459} |
| `sessionSyncPssKb` | {'int': 2459} |
| `storeFusePssKb` | {'int': 2459} |
| `supervisorPssKb` | {'int': 2459} |
| `systemdJournaldPssKb` | {'int': 2459} |
| `systemdOtherPssKb` | {'int': 2459} |
| `trustAnchorsPssKb` | {'int': 2459} |
| `uaGovernorPssKb` | {'int': 2459} |
| `unrecognizedNodeProcesses` | {'int': 2459} |
| `unrecognizedNodePssKb` | {'int': 2459} |
| `unrecognizedOtherPssKb` | {'int': 2459} |
| `webBotAuthPssKb` | {'int': 2459} |
| `websockifyPssKb` | {'int': 2459} |
| `windowRouterPssKb` | {'int': 2459} |
| `x11vncPssKb` | {'int': 2459} |
| `xfcePanelPssKb` | {'int': 2459} |
| `xfwm4PssKb` | {'int': 2459} |
| `xvfbPssKb` | {'int': 2459} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 486} |
| `kind` | {'str': 486} |
| `source` | {'str': 486} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2459 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
