# sandbox_telemetry_parse — 2026-12-31 06:47:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4284413 lines=6094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2765 |
| `process_role_sample` | 2765 |
| `store_fuse_start` | 552 |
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
| `chromeBrowserPssKb` | {'int': 2765} |
| `chromeGpuPssKb` | {'int': 2765} |
| `chromeOtherPssKb` | {'int': 2765} |
| `chromeProcesses` | {'int': 2765} |
| `chromeProfiles` | {'int': 2765} |
| `chromeRendererMaxPssKb` | {'int': 2765} |
| `chromeRendererPssKb` | {'int': 2765} |
| `chromeRenderers` | {'int': 2765} |
| `chromeTabs` | {'int': 2765} |
| `chromeTabsProbedProfiles` | {'int': 2765} |
| `chromeUtilityPssKb` | {'int': 2765} |
| `desktopPssKb` | {'int': 2765} |
| `hostPssKb` | {'int': 2765} |
| `initMode` | {'str': 2765} |
| `kind` | {'str': 2765} |
| `memAvailableKb` | {'int': 2765} |
| `memTotalKb` | {'int': 2765} |
| `memoryTuning` | {'bool': 2765} |
| `otherPssKb` | {'int': 2765} |
| `processes` | {'int': 2765} |
| `pssFallbackProcesses` | {'int': 2765} |
| `pssShmemKb` | {'int': 2765} |
| `shmemKb` | {'int': 2765} |
| `systemdProcesses` | {'int': 2765} |
| `systemdPssKb` | {'int': 2765} |
| `tmpfsDevShmKb` | {'int': 2765} |
| `tmpfsOtherKb` | {'int': 2765} |
| `tmpfsRunKb` | {'int': 2765} |
| `tmpfsRunUserKb` | {'int': 2765} |
| `tmpfsTailnetKb` | {'int': 2765} |
| `tmpfsTotalUsedKb` | {'int': 2765} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2765} |
| `boundedLogPssKb` | {'int': 2765} |
| `boxNodeOtherPssKb` | {'int': 2765} |
| `boxSystemPssKb` | {'int': 2765} |
| `cookiePersistPssKb` | {'int': 2765} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2765} |
| `desktopOtherPssKb` | {'int': 2765} |
| `egressTunnelPssKb` | {'int': 2765} |
| `execDaemonPrimaryPssKb` | {'int': 2765} |
| `execDaemonWindowProcesses` | {'int': 2765} |
| `execDaemonWindowPssKb` | {'int': 2765} |
| `exitWatchPssKb` | {'int': 2765} |
| `kind` | {'str': 2765} |
| `memoryTuning` | {'bool': 2765} |
| `memoryWatchPssKb` | {'int': 2765} |
| `picomPssKb` | {'int': 2765} |
| `playwrightServerPssKb` | {'int': 2765} |
| `playwrightWorkerPssKb` | {'int': 2765} |
| `sandHostPssKb` | {'int': 2765} |
| `sessionSyncPssKb` | {'int': 2765} |
| `storeFusePssKb` | {'int': 2765} |
| `supervisorPssKb` | {'int': 2765} |
| `systemdJournaldPssKb` | {'int': 2765} |
| `systemdOtherPssKb` | {'int': 2765} |
| `trustAnchorsPssKb` | {'int': 2765} |
| `uaGovernorPssKb` | {'int': 2765} |
| `unrecognizedNodeProcesses` | {'int': 2765} |
| `unrecognizedNodePssKb` | {'int': 2765} |
| `unrecognizedOtherPssKb` | {'int': 2765} |
| `webBotAuthPssKb` | {'int': 2765} |
| `websockifyPssKb` | {'int': 2765} |
| `windowRouterPssKb` | {'int': 2765} |
| `x11vncPssKb` | {'int': 2765} |
| `xfcePanelPssKb` | {'int': 2765} |
| `xfwm4PssKb` | {'int': 2765} |
| `xvfbPssKb` | {'int': 2765} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 552} |
| `kind` | {'str': 552} |
| `source` | {'str': 552} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2765 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
