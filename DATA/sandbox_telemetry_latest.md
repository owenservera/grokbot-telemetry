# sandbox_telemetry_parse — 2026-12-29 15:01:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1640163 lines=2343
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1058 |
| `process_role_sample` | 1058 |
| `store_fuse_start` | 219 |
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
| `chromeBrowserPssKb` | {'int': 1058} |
| `chromeGpuPssKb` | {'int': 1058} |
| `chromeOtherPssKb` | {'int': 1058} |
| `chromeProcesses` | {'int': 1058} |
| `chromeProfiles` | {'int': 1058} |
| `chromeRendererMaxPssKb` | {'int': 1058} |
| `chromeRendererPssKb` | {'int': 1058} |
| `chromeRenderers` | {'int': 1058} |
| `chromeTabs` | {'int': 1058} |
| `chromeTabsProbedProfiles` | {'int': 1058} |
| `chromeUtilityPssKb` | {'int': 1058} |
| `desktopPssKb` | {'int': 1058} |
| `hostPssKb` | {'int': 1058} |
| `initMode` | {'str': 1058} |
| `kind` | {'str': 1058} |
| `memAvailableKb` | {'int': 1058} |
| `memTotalKb` | {'int': 1058} |
| `memoryTuning` | {'bool': 1058} |
| `otherPssKb` | {'int': 1058} |
| `processes` | {'int': 1058} |
| `pssFallbackProcesses` | {'int': 1058} |
| `pssShmemKb` | {'int': 1058} |
| `shmemKb` | {'int': 1058} |
| `systemdProcesses` | {'int': 1058} |
| `systemdPssKb` | {'int': 1058} |
| `tmpfsDevShmKb` | {'int': 1058} |
| `tmpfsOtherKb` | {'int': 1058} |
| `tmpfsRunKb` | {'int': 1058} |
| `tmpfsRunUserKb` | {'int': 1058} |
| `tmpfsTailnetKb` | {'int': 1058} |
| `tmpfsTotalUsedKb` | {'int': 1058} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1058} |
| `boundedLogPssKb` | {'int': 1058} |
| `boxNodeOtherPssKb` | {'int': 1058} |
| `boxSystemPssKb` | {'int': 1058} |
| `cookiePersistPssKb` | {'int': 1058} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1058} |
| `desktopOtherPssKb` | {'int': 1058} |
| `egressTunnelPssKb` | {'int': 1058} |
| `execDaemonPrimaryPssKb` | {'int': 1058} |
| `execDaemonWindowProcesses` | {'int': 1058} |
| `execDaemonWindowPssKb` | {'int': 1058} |
| `exitWatchPssKb` | {'int': 1058} |
| `kind` | {'str': 1058} |
| `memoryTuning` | {'bool': 1058} |
| `memoryWatchPssKb` | {'int': 1058} |
| `picomPssKb` | {'int': 1058} |
| `playwrightServerPssKb` | {'int': 1058} |
| `playwrightWorkerPssKb` | {'int': 1058} |
| `sandHostPssKb` | {'int': 1058} |
| `sessionSyncPssKb` | {'int': 1058} |
| `storeFusePssKb` | {'int': 1058} |
| `supervisorPssKb` | {'int': 1058} |
| `systemdJournaldPssKb` | {'int': 1058} |
| `systemdOtherPssKb` | {'int': 1058} |
| `trustAnchorsPssKb` | {'int': 1058} |
| `uaGovernorPssKb` | {'int': 1058} |
| `unrecognizedNodeProcesses` | {'int': 1058} |
| `unrecognizedNodePssKb` | {'int': 1058} |
| `unrecognizedOtherPssKb` | {'int': 1058} |
| `webBotAuthPssKb` | {'int': 1058} |
| `websockifyPssKb` | {'int': 1058} |
| `windowRouterPssKb` | {'int': 1058} |
| `x11vncPssKb` | {'int': 1058} |
| `xfcePanelPssKb` | {'int': 1058} |
| `xfwm4PssKb` | {'int': 1058} |
| `xvfbPssKb` | {'int': 1058} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 219} |
| `kind` | {'str': 219} |
| `source` | {'str': 219} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1058 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
