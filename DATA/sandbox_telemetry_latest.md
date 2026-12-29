# sandbox_telemetry_parse — 2026-12-29 18:59:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1922911 lines=2736
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1241 |
| `process_role_sample` | 1241 |
| `store_fuse_start` | 246 |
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
| `chromeBrowserPssKb` | {'int': 1241} |
| `chromeGpuPssKb` | {'int': 1241} |
| `chromeOtherPssKb` | {'int': 1241} |
| `chromeProcesses` | {'int': 1241} |
| `chromeProfiles` | {'int': 1241} |
| `chromeRendererMaxPssKb` | {'int': 1241} |
| `chromeRendererPssKb` | {'int': 1241} |
| `chromeRenderers` | {'int': 1241} |
| `chromeTabs` | {'int': 1241} |
| `chromeTabsProbedProfiles` | {'int': 1241} |
| `chromeUtilityPssKb` | {'int': 1241} |
| `desktopPssKb` | {'int': 1241} |
| `hostPssKb` | {'int': 1241} |
| `initMode` | {'str': 1241} |
| `kind` | {'str': 1241} |
| `memAvailableKb` | {'int': 1241} |
| `memTotalKb` | {'int': 1241} |
| `memoryTuning` | {'bool': 1241} |
| `otherPssKb` | {'int': 1241} |
| `processes` | {'int': 1241} |
| `pssFallbackProcesses` | {'int': 1241} |
| `pssShmemKb` | {'int': 1241} |
| `shmemKb` | {'int': 1241} |
| `systemdProcesses` | {'int': 1241} |
| `systemdPssKb` | {'int': 1241} |
| `tmpfsDevShmKb` | {'int': 1241} |
| `tmpfsOtherKb` | {'int': 1241} |
| `tmpfsRunKb` | {'int': 1241} |
| `tmpfsRunUserKb` | {'int': 1241} |
| `tmpfsTailnetKb` | {'int': 1241} |
| `tmpfsTotalUsedKb` | {'int': 1241} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1241} |
| `boundedLogPssKb` | {'int': 1241} |
| `boxNodeOtherPssKb` | {'int': 1241} |
| `boxSystemPssKb` | {'int': 1241} |
| `cookiePersistPssKb` | {'int': 1241} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1241} |
| `desktopOtherPssKb` | {'int': 1241} |
| `egressTunnelPssKb` | {'int': 1241} |
| `execDaemonPrimaryPssKb` | {'int': 1241} |
| `execDaemonWindowProcesses` | {'int': 1241} |
| `execDaemonWindowPssKb` | {'int': 1241} |
| `exitWatchPssKb` | {'int': 1241} |
| `kind` | {'str': 1241} |
| `memoryTuning` | {'bool': 1241} |
| `memoryWatchPssKb` | {'int': 1241} |
| `picomPssKb` | {'int': 1241} |
| `playwrightServerPssKb` | {'int': 1241} |
| `playwrightWorkerPssKb` | {'int': 1241} |
| `sandHostPssKb` | {'int': 1241} |
| `sessionSyncPssKb` | {'int': 1241} |
| `storeFusePssKb` | {'int': 1241} |
| `supervisorPssKb` | {'int': 1241} |
| `systemdJournaldPssKb` | {'int': 1241} |
| `systemdOtherPssKb` | {'int': 1241} |
| `trustAnchorsPssKb` | {'int': 1241} |
| `uaGovernorPssKb` | {'int': 1241} |
| `unrecognizedNodeProcesses` | {'int': 1241} |
| `unrecognizedNodePssKb` | {'int': 1241} |
| `unrecognizedOtherPssKb` | {'int': 1241} |
| `webBotAuthPssKb` | {'int': 1241} |
| `websockifyPssKb` | {'int': 1241} |
| `windowRouterPssKb` | {'int': 1241} |
| `x11vncPssKb` | {'int': 1241} |
| `xfcePanelPssKb` | {'int': 1241} |
| `xfwm4PssKb` | {'int': 1241} |
| `xvfbPssKb` | {'int': 1241} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 246} |
| `kind` | {'str': 246} |
| `source` | {'str': 246} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1241 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
