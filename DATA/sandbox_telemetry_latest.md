# sandbox_telemetry_parse — 2026-12-31 14:26:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4780679 lines=6805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3085 |
| `process_role_sample` | 3085 |
| `store_fuse_start` | 623 |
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
| `chromeBrowserPssKb` | {'int': 3085} |
| `chromeGpuPssKb` | {'int': 3085} |
| `chromeOtherPssKb` | {'int': 3085} |
| `chromeProcesses` | {'int': 3085} |
| `chromeProfiles` | {'int': 3085} |
| `chromeRendererMaxPssKb` | {'int': 3085} |
| `chromeRendererPssKb` | {'int': 3085} |
| `chromeRenderers` | {'int': 3085} |
| `chromeTabs` | {'int': 3085} |
| `chromeTabsProbedProfiles` | {'int': 3085} |
| `chromeUtilityPssKb` | {'int': 3085} |
| `desktopPssKb` | {'int': 3085} |
| `hostPssKb` | {'int': 3085} |
| `initMode` | {'str': 3085} |
| `kind` | {'str': 3085} |
| `memAvailableKb` | {'int': 3085} |
| `memTotalKb` | {'int': 3085} |
| `memoryTuning` | {'bool': 3085} |
| `otherPssKb` | {'int': 3085} |
| `processes` | {'int': 3085} |
| `pssFallbackProcesses` | {'int': 3085} |
| `pssShmemKb` | {'int': 3085} |
| `shmemKb` | {'int': 3085} |
| `systemdProcesses` | {'int': 3085} |
| `systemdPssKb` | {'int': 3085} |
| `tmpfsDevShmKb` | {'int': 3085} |
| `tmpfsOtherKb` | {'int': 3085} |
| `tmpfsRunKb` | {'int': 3085} |
| `tmpfsRunUserKb` | {'int': 3085} |
| `tmpfsTailnetKb` | {'int': 3085} |
| `tmpfsTotalUsedKb` | {'int': 3085} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3085} |
| `boundedLogPssKb` | {'int': 3085} |
| `boxNodeOtherPssKb` | {'int': 3085} |
| `boxSystemPssKb` | {'int': 3085} |
| `cookiePersistPssKb` | {'int': 3085} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3085} |
| `desktopOtherPssKb` | {'int': 3085} |
| `egressTunnelPssKb` | {'int': 3085} |
| `execDaemonPrimaryPssKb` | {'int': 3085} |
| `execDaemonWindowProcesses` | {'int': 3085} |
| `execDaemonWindowPssKb` | {'int': 3085} |
| `exitWatchPssKb` | {'int': 3085} |
| `kind` | {'str': 3085} |
| `memoryTuning` | {'bool': 3085} |
| `memoryWatchPssKb` | {'int': 3085} |
| `picomPssKb` | {'int': 3085} |
| `playwrightServerPssKb` | {'int': 3085} |
| `playwrightWorkerPssKb` | {'int': 3085} |
| `sandHostPssKb` | {'int': 3085} |
| `sessionSyncPssKb` | {'int': 3085} |
| `storeFusePssKb` | {'int': 3085} |
| `supervisorPssKb` | {'int': 3085} |
| `systemdJournaldPssKb` | {'int': 3085} |
| `systemdOtherPssKb` | {'int': 3085} |
| `trustAnchorsPssKb` | {'int': 3085} |
| `uaGovernorPssKb` | {'int': 3085} |
| `unrecognizedNodeProcesses` | {'int': 3085} |
| `unrecognizedNodePssKb` | {'int': 3085} |
| `unrecognizedOtherPssKb` | {'int': 3085} |
| `webBotAuthPssKb` | {'int': 3085} |
| `websockifyPssKb` | {'int': 3085} |
| `windowRouterPssKb` | {'int': 3085} |
| `x11vncPssKb` | {'int': 3085} |
| `xfcePanelPssKb` | {'int': 3085} |
| `xfwm4PssKb` | {'int': 3085} |
| `xvfbPssKb` | {'int': 3085} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 623} |
| `kind` | {'str': 623} |
| `source` | {'str': 623} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3085 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
