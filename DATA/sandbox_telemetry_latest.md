# sandbox_telemetry_parse — 2026-12-29 18:44:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1899833 lines=2705
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1226 |
| `process_role_sample` | 1226 |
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
| `chromeBrowserPssKb` | {'int': 1226} |
| `chromeGpuPssKb` | {'int': 1226} |
| `chromeOtherPssKb` | {'int': 1226} |
| `chromeProcesses` | {'int': 1226} |
| `chromeProfiles` | {'int': 1226} |
| `chromeRendererMaxPssKb` | {'int': 1226} |
| `chromeRendererPssKb` | {'int': 1226} |
| `chromeRenderers` | {'int': 1226} |
| `chromeTabs` | {'int': 1226} |
| `chromeTabsProbedProfiles` | {'int': 1226} |
| `chromeUtilityPssKb` | {'int': 1226} |
| `desktopPssKb` | {'int': 1226} |
| `hostPssKb` | {'int': 1226} |
| `initMode` | {'str': 1226} |
| `kind` | {'str': 1226} |
| `memAvailableKb` | {'int': 1226} |
| `memTotalKb` | {'int': 1226} |
| `memoryTuning` | {'bool': 1226} |
| `otherPssKb` | {'int': 1226} |
| `processes` | {'int': 1226} |
| `pssFallbackProcesses` | {'int': 1226} |
| `pssShmemKb` | {'int': 1226} |
| `shmemKb` | {'int': 1226} |
| `systemdProcesses` | {'int': 1226} |
| `systemdPssKb` | {'int': 1226} |
| `tmpfsDevShmKb` | {'int': 1226} |
| `tmpfsOtherKb` | {'int': 1226} |
| `tmpfsRunKb` | {'int': 1226} |
| `tmpfsRunUserKb` | {'int': 1226} |
| `tmpfsTailnetKb` | {'int': 1226} |
| `tmpfsTotalUsedKb` | {'int': 1226} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1226} |
| `boundedLogPssKb` | {'int': 1226} |
| `boxNodeOtherPssKb` | {'int': 1226} |
| `boxSystemPssKb` | {'int': 1226} |
| `cookiePersistPssKb` | {'int': 1226} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1226} |
| `desktopOtherPssKb` | {'int': 1226} |
| `egressTunnelPssKb` | {'int': 1226} |
| `execDaemonPrimaryPssKb` | {'int': 1226} |
| `execDaemonWindowProcesses` | {'int': 1226} |
| `execDaemonWindowPssKb` | {'int': 1226} |
| `exitWatchPssKb` | {'int': 1226} |
| `kind` | {'str': 1226} |
| `memoryTuning` | {'bool': 1226} |
| `memoryWatchPssKb` | {'int': 1226} |
| `picomPssKb` | {'int': 1226} |
| `playwrightServerPssKb` | {'int': 1226} |
| `playwrightWorkerPssKb` | {'int': 1226} |
| `sandHostPssKb` | {'int': 1226} |
| `sessionSyncPssKb` | {'int': 1226} |
| `storeFusePssKb` | {'int': 1226} |
| `supervisorPssKb` | {'int': 1226} |
| `systemdJournaldPssKb` | {'int': 1226} |
| `systemdOtherPssKb` | {'int': 1226} |
| `trustAnchorsPssKb` | {'int': 1226} |
| `uaGovernorPssKb` | {'int': 1226} |
| `unrecognizedNodeProcesses` | {'int': 1226} |
| `unrecognizedNodePssKb` | {'int': 1226} |
| `unrecognizedOtherPssKb` | {'int': 1226} |
| `webBotAuthPssKb` | {'int': 1226} |
| `websockifyPssKb` | {'int': 1226} |
| `windowRouterPssKb` | {'int': 1226} |
| `x11vncPssKb` | {'int': 1226} |
| `xfcePanelPssKb` | {'int': 1226} |
| `xfwm4PssKb` | {'int': 1226} |
| `xvfbPssKb` | {'int': 1226} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1226 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
