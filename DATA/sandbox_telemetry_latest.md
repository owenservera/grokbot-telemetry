# sandbox_telemetry_parse — 2026-12-29 20:29:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2029649 lines=2885
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1310 |
| `process_role_sample` | 1310 |
| `store_fuse_start` | 257 |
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
| `chromeBrowserPssKb` | {'int': 1310} |
| `chromeGpuPssKb` | {'int': 1310} |
| `chromeOtherPssKb` | {'int': 1310} |
| `chromeProcesses` | {'int': 1310} |
| `chromeProfiles` | {'int': 1310} |
| `chromeRendererMaxPssKb` | {'int': 1310} |
| `chromeRendererPssKb` | {'int': 1310} |
| `chromeRenderers` | {'int': 1310} |
| `chromeTabs` | {'int': 1310} |
| `chromeTabsProbedProfiles` | {'int': 1310} |
| `chromeUtilityPssKb` | {'int': 1310} |
| `desktopPssKb` | {'int': 1310} |
| `hostPssKb` | {'int': 1310} |
| `initMode` | {'str': 1310} |
| `kind` | {'str': 1310} |
| `memAvailableKb` | {'int': 1310} |
| `memTotalKb` | {'int': 1310} |
| `memoryTuning` | {'bool': 1310} |
| `otherPssKb` | {'int': 1310} |
| `processes` | {'int': 1310} |
| `pssFallbackProcesses` | {'int': 1310} |
| `pssShmemKb` | {'int': 1310} |
| `shmemKb` | {'int': 1310} |
| `systemdProcesses` | {'int': 1310} |
| `systemdPssKb` | {'int': 1310} |
| `tmpfsDevShmKb` | {'int': 1310} |
| `tmpfsOtherKb` | {'int': 1310} |
| `tmpfsRunKb` | {'int': 1310} |
| `tmpfsRunUserKb` | {'int': 1310} |
| `tmpfsTailnetKb` | {'int': 1310} |
| `tmpfsTotalUsedKb` | {'int': 1310} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1310} |
| `boundedLogPssKb` | {'int': 1310} |
| `boxNodeOtherPssKb` | {'int': 1310} |
| `boxSystemPssKb` | {'int': 1310} |
| `cookiePersistPssKb` | {'int': 1310} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1310} |
| `desktopOtherPssKb` | {'int': 1310} |
| `egressTunnelPssKb` | {'int': 1310} |
| `execDaemonPrimaryPssKb` | {'int': 1310} |
| `execDaemonWindowProcesses` | {'int': 1310} |
| `execDaemonWindowPssKb` | {'int': 1310} |
| `exitWatchPssKb` | {'int': 1310} |
| `kind` | {'str': 1310} |
| `memoryTuning` | {'bool': 1310} |
| `memoryWatchPssKb` | {'int': 1310} |
| `picomPssKb` | {'int': 1310} |
| `playwrightServerPssKb` | {'int': 1310} |
| `playwrightWorkerPssKb` | {'int': 1310} |
| `sandHostPssKb` | {'int': 1310} |
| `sessionSyncPssKb` | {'int': 1310} |
| `storeFusePssKb` | {'int': 1310} |
| `supervisorPssKb` | {'int': 1310} |
| `systemdJournaldPssKb` | {'int': 1310} |
| `systemdOtherPssKb` | {'int': 1310} |
| `trustAnchorsPssKb` | {'int': 1310} |
| `uaGovernorPssKb` | {'int': 1310} |
| `unrecognizedNodeProcesses` | {'int': 1310} |
| `unrecognizedNodePssKb` | {'int': 1310} |
| `unrecognizedOtherPssKb` | {'int': 1310} |
| `webBotAuthPssKb` | {'int': 1310} |
| `websockifyPssKb` | {'int': 1310} |
| `windowRouterPssKb` | {'int': 1310} |
| `x11vncPssKb` | {'int': 1310} |
| `xfcePanelPssKb` | {'int': 1310} |
| `xfwm4PssKb` | {'int': 1310} |
| `xvfbPssKb` | {'int': 1310} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 257} |
| `kind` | {'str': 257} |
| `source` | {'str': 257} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1310 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
