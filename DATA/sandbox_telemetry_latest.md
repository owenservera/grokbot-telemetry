# sandbox_telemetry_parse — 2026-12-31 16:19:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4904866 lines=6985
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3165 |
| `process_role_sample` | 3165 |
| `store_fuse_start` | 643 |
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
| `chromeBrowserPssKb` | {'int': 3165} |
| `chromeGpuPssKb` | {'int': 3165} |
| `chromeOtherPssKb` | {'int': 3165} |
| `chromeProcesses` | {'int': 3165} |
| `chromeProfiles` | {'int': 3165} |
| `chromeRendererMaxPssKb` | {'int': 3165} |
| `chromeRendererPssKb` | {'int': 3165} |
| `chromeRenderers` | {'int': 3165} |
| `chromeTabs` | {'int': 3165} |
| `chromeTabsProbedProfiles` | {'int': 3165} |
| `chromeUtilityPssKb` | {'int': 3165} |
| `desktopPssKb` | {'int': 3165} |
| `hostPssKb` | {'int': 3165} |
| `initMode` | {'str': 3165} |
| `kind` | {'str': 3165} |
| `memAvailableKb` | {'int': 3165} |
| `memTotalKb` | {'int': 3165} |
| `memoryTuning` | {'bool': 3165} |
| `otherPssKb` | {'int': 3165} |
| `processes` | {'int': 3165} |
| `pssFallbackProcesses` | {'int': 3165} |
| `pssShmemKb` | {'int': 3165} |
| `shmemKb` | {'int': 3165} |
| `systemdProcesses` | {'int': 3165} |
| `systemdPssKb` | {'int': 3165} |
| `tmpfsDevShmKb` | {'int': 3165} |
| `tmpfsOtherKb` | {'int': 3165} |
| `tmpfsRunKb` | {'int': 3165} |
| `tmpfsRunUserKb` | {'int': 3165} |
| `tmpfsTailnetKb` | {'int': 3165} |
| `tmpfsTotalUsedKb` | {'int': 3165} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3165} |
| `boundedLogPssKb` | {'int': 3165} |
| `boxNodeOtherPssKb` | {'int': 3165} |
| `boxSystemPssKb` | {'int': 3165} |
| `cookiePersistPssKb` | {'int': 3165} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3165} |
| `desktopOtherPssKb` | {'int': 3165} |
| `egressTunnelPssKb` | {'int': 3165} |
| `execDaemonPrimaryPssKb` | {'int': 3165} |
| `execDaemonWindowProcesses` | {'int': 3165} |
| `execDaemonWindowPssKb` | {'int': 3165} |
| `exitWatchPssKb` | {'int': 3165} |
| `kind` | {'str': 3165} |
| `memoryTuning` | {'bool': 3165} |
| `memoryWatchPssKb` | {'int': 3165} |
| `picomPssKb` | {'int': 3165} |
| `playwrightServerPssKb` | {'int': 3165} |
| `playwrightWorkerPssKb` | {'int': 3165} |
| `sandHostPssKb` | {'int': 3165} |
| `sessionSyncPssKb` | {'int': 3165} |
| `storeFusePssKb` | {'int': 3165} |
| `supervisorPssKb` | {'int': 3165} |
| `systemdJournaldPssKb` | {'int': 3165} |
| `systemdOtherPssKb` | {'int': 3165} |
| `trustAnchorsPssKb` | {'int': 3165} |
| `uaGovernorPssKb` | {'int': 3165} |
| `unrecognizedNodeProcesses` | {'int': 3165} |
| `unrecognizedNodePssKb` | {'int': 3165} |
| `unrecognizedOtherPssKb` | {'int': 3165} |
| `webBotAuthPssKb` | {'int': 3165} |
| `websockifyPssKb` | {'int': 3165} |
| `windowRouterPssKb` | {'int': 3165} |
| `x11vncPssKb` | {'int': 3165} |
| `xfcePanelPssKb` | {'int': 3165} |
| `xfwm4PssKb` | {'int': 3165} |
| `xvfbPssKb` | {'int': 3165} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 643} |
| `kind` | {'str': 643} |
| `source` | {'str': 643} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3165 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
