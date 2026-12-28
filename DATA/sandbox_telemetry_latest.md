# sandbox_telemetry_parse — 2026-12-28 23:35:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=634410 lines=910
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 409 |
| `process_role_sample` | 409 |
| `store_fuse_start` | 84 |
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
| `chromeBrowserPssKb` | {'int': 409} |
| `chromeGpuPssKb` | {'int': 409} |
| `chromeOtherPssKb` | {'int': 409} |
| `chromeProcesses` | {'int': 409} |
| `chromeProfiles` | {'int': 409} |
| `chromeRendererMaxPssKb` | {'int': 409} |
| `chromeRendererPssKb` | {'int': 409} |
| `chromeRenderers` | {'int': 409} |
| `chromeTabs` | {'int': 409} |
| `chromeTabsProbedProfiles` | {'int': 409} |
| `chromeUtilityPssKb` | {'int': 409} |
| `desktopPssKb` | {'int': 409} |
| `hostPssKb` | {'int': 409} |
| `initMode` | {'str': 409} |
| `kind` | {'str': 409} |
| `memAvailableKb` | {'int': 409} |
| `memTotalKb` | {'int': 409} |
| `memoryTuning` | {'bool': 409} |
| `otherPssKb` | {'int': 409} |
| `processes` | {'int': 409} |
| `pssFallbackProcesses` | {'int': 409} |
| `pssShmemKb` | {'int': 409} |
| `shmemKb` | {'int': 409} |
| `systemdProcesses` | {'int': 409} |
| `systemdPssKb` | {'int': 409} |
| `tmpfsDevShmKb` | {'int': 409} |
| `tmpfsOtherKb` | {'int': 409} |
| `tmpfsRunKb` | {'int': 409} |
| `tmpfsRunUserKb` | {'int': 409} |
| `tmpfsTailnetKb` | {'int': 409} |
| `tmpfsTotalUsedKb` | {'int': 409} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 409} |
| `boundedLogPssKb` | {'int': 409} |
| `boxNodeOtherPssKb` | {'int': 409} |
| `boxSystemPssKb` | {'int': 409} |
| `cookiePersistPssKb` | {'int': 409} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 409} |
| `desktopOtherPssKb` | {'int': 409} |
| `egressTunnelPssKb` | {'int': 409} |
| `execDaemonPrimaryPssKb` | {'int': 409} |
| `execDaemonWindowProcesses` | {'int': 409} |
| `execDaemonWindowPssKb` | {'int': 409} |
| `exitWatchPssKb` | {'int': 409} |
| `kind` | {'str': 409} |
| `memoryTuning` | {'bool': 409} |
| `memoryWatchPssKb` | {'int': 409} |
| `picomPssKb` | {'int': 409} |
| `playwrightServerPssKb` | {'int': 409} |
| `playwrightWorkerPssKb` | {'int': 409} |
| `sandHostPssKb` | {'int': 409} |
| `sessionSyncPssKb` | {'int': 409} |
| `storeFusePssKb` | {'int': 409} |
| `supervisorPssKb` | {'int': 409} |
| `systemdJournaldPssKb` | {'int': 409} |
| `systemdOtherPssKb` | {'int': 409} |
| `trustAnchorsPssKb` | {'int': 409} |
| `uaGovernorPssKb` | {'int': 409} |
| `unrecognizedNodeProcesses` | {'int': 409} |
| `unrecognizedNodePssKb` | {'int': 409} |
| `unrecognizedOtherPssKb` | {'int': 409} |
| `webBotAuthPssKb` | {'int': 409} |
| `websockifyPssKb` | {'int': 409} |
| `windowRouterPssKb` | {'int': 409} |
| `x11vncPssKb` | {'int': 409} |
| `xfcePanelPssKb` | {'int': 409} |
| `xfwm4PssKb` | {'int': 409} |
| `xvfbPssKb` | {'int': 409} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 84} |
| `kind` | {'str': 84} |
| `source` | {'str': 84} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=409 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
