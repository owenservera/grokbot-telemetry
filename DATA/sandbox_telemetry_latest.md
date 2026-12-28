# sandbox_telemetry_parse — 2026-12-28 23:53:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=651513 lines=935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 420 |
| `process_role_sample` | 420 |
| `store_fuse_start` | 87 |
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
| `chromeBrowserPssKb` | {'int': 420} |
| `chromeGpuPssKb` | {'int': 420} |
| `chromeOtherPssKb` | {'int': 420} |
| `chromeProcesses` | {'int': 420} |
| `chromeProfiles` | {'int': 420} |
| `chromeRendererMaxPssKb` | {'int': 420} |
| `chromeRendererPssKb` | {'int': 420} |
| `chromeRenderers` | {'int': 420} |
| `chromeTabs` | {'int': 420} |
| `chromeTabsProbedProfiles` | {'int': 420} |
| `chromeUtilityPssKb` | {'int': 420} |
| `desktopPssKb` | {'int': 420} |
| `hostPssKb` | {'int': 420} |
| `initMode` | {'str': 420} |
| `kind` | {'str': 420} |
| `memAvailableKb` | {'int': 420} |
| `memTotalKb` | {'int': 420} |
| `memoryTuning` | {'bool': 420} |
| `otherPssKb` | {'int': 420} |
| `processes` | {'int': 420} |
| `pssFallbackProcesses` | {'int': 420} |
| `pssShmemKb` | {'int': 420} |
| `shmemKb` | {'int': 420} |
| `systemdProcesses` | {'int': 420} |
| `systemdPssKb` | {'int': 420} |
| `tmpfsDevShmKb` | {'int': 420} |
| `tmpfsOtherKb` | {'int': 420} |
| `tmpfsRunKb` | {'int': 420} |
| `tmpfsRunUserKb` | {'int': 420} |
| `tmpfsTailnetKb` | {'int': 420} |
| `tmpfsTotalUsedKb` | {'int': 420} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 420} |
| `boundedLogPssKb` | {'int': 420} |
| `boxNodeOtherPssKb` | {'int': 420} |
| `boxSystemPssKb` | {'int': 420} |
| `cookiePersistPssKb` | {'int': 420} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 420} |
| `desktopOtherPssKb` | {'int': 420} |
| `egressTunnelPssKb` | {'int': 420} |
| `execDaemonPrimaryPssKb` | {'int': 420} |
| `execDaemonWindowProcesses` | {'int': 420} |
| `execDaemonWindowPssKb` | {'int': 420} |
| `exitWatchPssKb` | {'int': 420} |
| `kind` | {'str': 420} |
| `memoryTuning` | {'bool': 420} |
| `memoryWatchPssKb` | {'int': 420} |
| `picomPssKb` | {'int': 420} |
| `playwrightServerPssKb` | {'int': 420} |
| `playwrightWorkerPssKb` | {'int': 420} |
| `sandHostPssKb` | {'int': 420} |
| `sessionSyncPssKb` | {'int': 420} |
| `storeFusePssKb` | {'int': 420} |
| `supervisorPssKb` | {'int': 420} |
| `systemdJournaldPssKb` | {'int': 420} |
| `systemdOtherPssKb` | {'int': 420} |
| `trustAnchorsPssKb` | {'int': 420} |
| `uaGovernorPssKb` | {'int': 420} |
| `unrecognizedNodeProcesses` | {'int': 420} |
| `unrecognizedNodePssKb` | {'int': 420} |
| `unrecognizedOtherPssKb` | {'int': 420} |
| `webBotAuthPssKb` | {'int': 420} |
| `websockifyPssKb` | {'int': 420} |
| `windowRouterPssKb` | {'int': 420} |
| `x11vncPssKb` | {'int': 420} |
| `xfcePanelPssKb` | {'int': 420} |
| `xfwm4PssKb` | {'int': 420} |
| `xvfbPssKb` | {'int': 420} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 87} |
| `kind` | {'str': 87} |
| `source` | {'str': 87} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=420 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
