# sandbox_telemetry_parse — 2026-12-29 15:49:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1691273 lines=2416
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1091 |
| `process_role_sample` | 1091 |
| `store_fuse_start` | 226 |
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
| `chromeBrowserPssKb` | {'int': 1091} |
| `chromeGpuPssKb` | {'int': 1091} |
| `chromeOtherPssKb` | {'int': 1091} |
| `chromeProcesses` | {'int': 1091} |
| `chromeProfiles` | {'int': 1091} |
| `chromeRendererMaxPssKb` | {'int': 1091} |
| `chromeRendererPssKb` | {'int': 1091} |
| `chromeRenderers` | {'int': 1091} |
| `chromeTabs` | {'int': 1091} |
| `chromeTabsProbedProfiles` | {'int': 1091} |
| `chromeUtilityPssKb` | {'int': 1091} |
| `desktopPssKb` | {'int': 1091} |
| `hostPssKb` | {'int': 1091} |
| `initMode` | {'str': 1091} |
| `kind` | {'str': 1091} |
| `memAvailableKb` | {'int': 1091} |
| `memTotalKb` | {'int': 1091} |
| `memoryTuning` | {'bool': 1091} |
| `otherPssKb` | {'int': 1091} |
| `processes` | {'int': 1091} |
| `pssFallbackProcesses` | {'int': 1091} |
| `pssShmemKb` | {'int': 1091} |
| `shmemKb` | {'int': 1091} |
| `systemdProcesses` | {'int': 1091} |
| `systemdPssKb` | {'int': 1091} |
| `tmpfsDevShmKb` | {'int': 1091} |
| `tmpfsOtherKb` | {'int': 1091} |
| `tmpfsRunKb` | {'int': 1091} |
| `tmpfsRunUserKb` | {'int': 1091} |
| `tmpfsTailnetKb` | {'int': 1091} |
| `tmpfsTotalUsedKb` | {'int': 1091} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1091} |
| `boundedLogPssKb` | {'int': 1091} |
| `boxNodeOtherPssKb` | {'int': 1091} |
| `boxSystemPssKb` | {'int': 1091} |
| `cookiePersistPssKb` | {'int': 1091} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1091} |
| `desktopOtherPssKb` | {'int': 1091} |
| `egressTunnelPssKb` | {'int': 1091} |
| `execDaemonPrimaryPssKb` | {'int': 1091} |
| `execDaemonWindowProcesses` | {'int': 1091} |
| `execDaemonWindowPssKb` | {'int': 1091} |
| `exitWatchPssKb` | {'int': 1091} |
| `kind` | {'str': 1091} |
| `memoryTuning` | {'bool': 1091} |
| `memoryWatchPssKb` | {'int': 1091} |
| `picomPssKb` | {'int': 1091} |
| `playwrightServerPssKb` | {'int': 1091} |
| `playwrightWorkerPssKb` | {'int': 1091} |
| `sandHostPssKb` | {'int': 1091} |
| `sessionSyncPssKb` | {'int': 1091} |
| `storeFusePssKb` | {'int': 1091} |
| `supervisorPssKb` | {'int': 1091} |
| `systemdJournaldPssKb` | {'int': 1091} |
| `systemdOtherPssKb` | {'int': 1091} |
| `trustAnchorsPssKb` | {'int': 1091} |
| `uaGovernorPssKb` | {'int': 1091} |
| `unrecognizedNodeProcesses` | {'int': 1091} |
| `unrecognizedNodePssKb` | {'int': 1091} |
| `unrecognizedOtherPssKb` | {'int': 1091} |
| `webBotAuthPssKb` | {'int': 1091} |
| `websockifyPssKb` | {'int': 1091} |
| `windowRouterPssKb` | {'int': 1091} |
| `x11vncPssKb` | {'int': 1091} |
| `xfcePanelPssKb` | {'int': 1091} |
| `xfwm4PssKb` | {'int': 1091} |
| `xvfbPssKb` | {'int': 1091} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 226} |
| `kind` | {'str': 226} |
| `source` | {'str': 226} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1091 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
