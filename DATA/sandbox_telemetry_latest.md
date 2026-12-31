# sandbox_telemetry_parse — 2026-12-31 11:40:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4600627 lines=6545
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2969 |
| `process_role_sample` | 2969 |
| `store_fuse_start` | 595 |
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
| `chromeBrowserPssKb` | {'int': 2969} |
| `chromeGpuPssKb` | {'int': 2969} |
| `chromeOtherPssKb` | {'int': 2969} |
| `chromeProcesses` | {'int': 2969} |
| `chromeProfiles` | {'int': 2969} |
| `chromeRendererMaxPssKb` | {'int': 2969} |
| `chromeRendererPssKb` | {'int': 2969} |
| `chromeRenderers` | {'int': 2969} |
| `chromeTabs` | {'int': 2969} |
| `chromeTabsProbedProfiles` | {'int': 2969} |
| `chromeUtilityPssKb` | {'int': 2969} |
| `desktopPssKb` | {'int': 2969} |
| `hostPssKb` | {'int': 2969} |
| `initMode` | {'str': 2969} |
| `kind` | {'str': 2969} |
| `memAvailableKb` | {'int': 2969} |
| `memTotalKb` | {'int': 2969} |
| `memoryTuning` | {'bool': 2969} |
| `otherPssKb` | {'int': 2969} |
| `processes` | {'int': 2969} |
| `pssFallbackProcesses` | {'int': 2969} |
| `pssShmemKb` | {'int': 2969} |
| `shmemKb` | {'int': 2969} |
| `systemdProcesses` | {'int': 2969} |
| `systemdPssKb` | {'int': 2969} |
| `tmpfsDevShmKb` | {'int': 2969} |
| `tmpfsOtherKb` | {'int': 2969} |
| `tmpfsRunKb` | {'int': 2969} |
| `tmpfsRunUserKb` | {'int': 2969} |
| `tmpfsTailnetKb` | {'int': 2969} |
| `tmpfsTotalUsedKb` | {'int': 2969} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2969} |
| `boundedLogPssKb` | {'int': 2969} |
| `boxNodeOtherPssKb` | {'int': 2969} |
| `boxSystemPssKb` | {'int': 2969} |
| `cookiePersistPssKb` | {'int': 2969} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2969} |
| `desktopOtherPssKb` | {'int': 2969} |
| `egressTunnelPssKb` | {'int': 2969} |
| `execDaemonPrimaryPssKb` | {'int': 2969} |
| `execDaemonWindowProcesses` | {'int': 2969} |
| `execDaemonWindowPssKb` | {'int': 2969} |
| `exitWatchPssKb` | {'int': 2969} |
| `kind` | {'str': 2969} |
| `memoryTuning` | {'bool': 2969} |
| `memoryWatchPssKb` | {'int': 2969} |
| `picomPssKb` | {'int': 2969} |
| `playwrightServerPssKb` | {'int': 2969} |
| `playwrightWorkerPssKb` | {'int': 2969} |
| `sandHostPssKb` | {'int': 2969} |
| `sessionSyncPssKb` | {'int': 2969} |
| `storeFusePssKb` | {'int': 2969} |
| `supervisorPssKb` | {'int': 2969} |
| `systemdJournaldPssKb` | {'int': 2969} |
| `systemdOtherPssKb` | {'int': 2969} |
| `trustAnchorsPssKb` | {'int': 2969} |
| `uaGovernorPssKb` | {'int': 2969} |
| `unrecognizedNodeProcesses` | {'int': 2969} |
| `unrecognizedNodePssKb` | {'int': 2969} |
| `unrecognizedOtherPssKb` | {'int': 2969} |
| `webBotAuthPssKb` | {'int': 2969} |
| `websockifyPssKb` | {'int': 2969} |
| `windowRouterPssKb` | {'int': 2969} |
| `x11vncPssKb` | {'int': 2969} |
| `xfcePanelPssKb` | {'int': 2969} |
| `xfwm4PssKb` | {'int': 2969} |
| `xvfbPssKb` | {'int': 2969} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 595} |
| `kind` | {'str': 595} |
| `source` | {'str': 595} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2969 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
