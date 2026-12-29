# sandbox_telemetry_parse — 2026-12-29 18:37:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1889084 lines=2691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1219 |
| `process_role_sample` | 1219 |
| `store_fuse_start` | 245 |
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
| `chromeBrowserPssKb` | {'int': 1219} |
| `chromeGpuPssKb` | {'int': 1219} |
| `chromeOtherPssKb` | {'int': 1219} |
| `chromeProcesses` | {'int': 1219} |
| `chromeProfiles` | {'int': 1219} |
| `chromeRendererMaxPssKb` | {'int': 1219} |
| `chromeRendererPssKb` | {'int': 1219} |
| `chromeRenderers` | {'int': 1219} |
| `chromeTabs` | {'int': 1219} |
| `chromeTabsProbedProfiles` | {'int': 1219} |
| `chromeUtilityPssKb` | {'int': 1219} |
| `desktopPssKb` | {'int': 1219} |
| `hostPssKb` | {'int': 1219} |
| `initMode` | {'str': 1219} |
| `kind` | {'str': 1219} |
| `memAvailableKb` | {'int': 1219} |
| `memTotalKb` | {'int': 1219} |
| `memoryTuning` | {'bool': 1219} |
| `otherPssKb` | {'int': 1219} |
| `processes` | {'int': 1219} |
| `pssFallbackProcesses` | {'int': 1219} |
| `pssShmemKb` | {'int': 1219} |
| `shmemKb` | {'int': 1219} |
| `systemdProcesses` | {'int': 1219} |
| `systemdPssKb` | {'int': 1219} |
| `tmpfsDevShmKb` | {'int': 1219} |
| `tmpfsOtherKb` | {'int': 1219} |
| `tmpfsRunKb` | {'int': 1219} |
| `tmpfsRunUserKb` | {'int': 1219} |
| `tmpfsTailnetKb` | {'int': 1219} |
| `tmpfsTotalUsedKb` | {'int': 1219} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1219} |
| `boundedLogPssKb` | {'int': 1219} |
| `boxNodeOtherPssKb` | {'int': 1219} |
| `boxSystemPssKb` | {'int': 1219} |
| `cookiePersistPssKb` | {'int': 1219} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1219} |
| `desktopOtherPssKb` | {'int': 1219} |
| `egressTunnelPssKb` | {'int': 1219} |
| `execDaemonPrimaryPssKb` | {'int': 1219} |
| `execDaemonWindowProcesses` | {'int': 1219} |
| `execDaemonWindowPssKb` | {'int': 1219} |
| `exitWatchPssKb` | {'int': 1219} |
| `kind` | {'str': 1219} |
| `memoryTuning` | {'bool': 1219} |
| `memoryWatchPssKb` | {'int': 1219} |
| `picomPssKb` | {'int': 1219} |
| `playwrightServerPssKb` | {'int': 1219} |
| `playwrightWorkerPssKb` | {'int': 1219} |
| `sandHostPssKb` | {'int': 1219} |
| `sessionSyncPssKb` | {'int': 1219} |
| `storeFusePssKb` | {'int': 1219} |
| `supervisorPssKb` | {'int': 1219} |
| `systemdJournaldPssKb` | {'int': 1219} |
| `systemdOtherPssKb` | {'int': 1219} |
| `trustAnchorsPssKb` | {'int': 1219} |
| `uaGovernorPssKb` | {'int': 1219} |
| `unrecognizedNodeProcesses` | {'int': 1219} |
| `unrecognizedNodePssKb` | {'int': 1219} |
| `unrecognizedOtherPssKb` | {'int': 1219} |
| `webBotAuthPssKb` | {'int': 1219} |
| `websockifyPssKb` | {'int': 1219} |
| `windowRouterPssKb` | {'int': 1219} |
| `x11vncPssKb` | {'int': 1219} |
| `xfcePanelPssKb` | {'int': 1219} |
| `xfwm4PssKb` | {'int': 1219} |
| `xvfbPssKb` | {'int': 1219} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1219 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
