# sandbox_telemetry_parse — 2026-12-29 15:06:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1644837 lines=2350
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1061 |
| `process_role_sample` | 1061 |
| `store_fuse_start` | 220 |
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
| `chromeBrowserPssKb` | {'int': 1061} |
| `chromeGpuPssKb` | {'int': 1061} |
| `chromeOtherPssKb` | {'int': 1061} |
| `chromeProcesses` | {'int': 1061} |
| `chromeProfiles` | {'int': 1061} |
| `chromeRendererMaxPssKb` | {'int': 1061} |
| `chromeRendererPssKb` | {'int': 1061} |
| `chromeRenderers` | {'int': 1061} |
| `chromeTabs` | {'int': 1061} |
| `chromeTabsProbedProfiles` | {'int': 1061} |
| `chromeUtilityPssKb` | {'int': 1061} |
| `desktopPssKb` | {'int': 1061} |
| `hostPssKb` | {'int': 1061} |
| `initMode` | {'str': 1061} |
| `kind` | {'str': 1061} |
| `memAvailableKb` | {'int': 1061} |
| `memTotalKb` | {'int': 1061} |
| `memoryTuning` | {'bool': 1061} |
| `otherPssKb` | {'int': 1061} |
| `processes` | {'int': 1061} |
| `pssFallbackProcesses` | {'int': 1061} |
| `pssShmemKb` | {'int': 1061} |
| `shmemKb` | {'int': 1061} |
| `systemdProcesses` | {'int': 1061} |
| `systemdPssKb` | {'int': 1061} |
| `tmpfsDevShmKb` | {'int': 1061} |
| `tmpfsOtherKb` | {'int': 1061} |
| `tmpfsRunKb` | {'int': 1061} |
| `tmpfsRunUserKb` | {'int': 1061} |
| `tmpfsTailnetKb` | {'int': 1061} |
| `tmpfsTotalUsedKb` | {'int': 1061} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1061} |
| `boundedLogPssKb` | {'int': 1061} |
| `boxNodeOtherPssKb` | {'int': 1061} |
| `boxSystemPssKb` | {'int': 1061} |
| `cookiePersistPssKb` | {'int': 1061} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1061} |
| `desktopOtherPssKb` | {'int': 1061} |
| `egressTunnelPssKb` | {'int': 1061} |
| `execDaemonPrimaryPssKb` | {'int': 1061} |
| `execDaemonWindowProcesses` | {'int': 1061} |
| `execDaemonWindowPssKb` | {'int': 1061} |
| `exitWatchPssKb` | {'int': 1061} |
| `kind` | {'str': 1061} |
| `memoryTuning` | {'bool': 1061} |
| `memoryWatchPssKb` | {'int': 1061} |
| `picomPssKb` | {'int': 1061} |
| `playwrightServerPssKb` | {'int': 1061} |
| `playwrightWorkerPssKb` | {'int': 1061} |
| `sandHostPssKb` | {'int': 1061} |
| `sessionSyncPssKb` | {'int': 1061} |
| `storeFusePssKb` | {'int': 1061} |
| `supervisorPssKb` | {'int': 1061} |
| `systemdJournaldPssKb` | {'int': 1061} |
| `systemdOtherPssKb` | {'int': 1061} |
| `trustAnchorsPssKb` | {'int': 1061} |
| `uaGovernorPssKb` | {'int': 1061} |
| `unrecognizedNodeProcesses` | {'int': 1061} |
| `unrecognizedNodePssKb` | {'int': 1061} |
| `unrecognizedOtherPssKb` | {'int': 1061} |
| `webBotAuthPssKb` | {'int': 1061} |
| `websockifyPssKb` | {'int': 1061} |
| `windowRouterPssKb` | {'int': 1061} |
| `x11vncPssKb` | {'int': 1061} |
| `xfcePanelPssKb` | {'int': 1061} |
| `xfwm4PssKb` | {'int': 1061} |
| `xvfbPssKb` | {'int': 1061} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 220} |
| `kind` | {'str': 220} |
| `source` | {'str': 220} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1061 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
