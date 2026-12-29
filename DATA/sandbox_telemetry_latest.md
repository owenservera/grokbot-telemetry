# sandbox_telemetry_parse — 2026-12-29 09:13:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1267965 lines=1807
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 818 |
| `process_role_sample` | 818 |
| `store_fuse_start` | 163 |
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
| `chromeBrowserPssKb` | {'int': 818} |
| `chromeGpuPssKb` | {'int': 818} |
| `chromeOtherPssKb` | {'int': 818} |
| `chromeProcesses` | {'int': 818} |
| `chromeProfiles` | {'int': 818} |
| `chromeRendererMaxPssKb` | {'int': 818} |
| `chromeRendererPssKb` | {'int': 818} |
| `chromeRenderers` | {'int': 818} |
| `chromeTabs` | {'int': 818} |
| `chromeTabsProbedProfiles` | {'int': 818} |
| `chromeUtilityPssKb` | {'int': 818} |
| `desktopPssKb` | {'int': 818} |
| `hostPssKb` | {'int': 818} |
| `initMode` | {'str': 818} |
| `kind` | {'str': 818} |
| `memAvailableKb` | {'int': 818} |
| `memTotalKb` | {'int': 818} |
| `memoryTuning` | {'bool': 818} |
| `otherPssKb` | {'int': 818} |
| `processes` | {'int': 818} |
| `pssFallbackProcesses` | {'int': 818} |
| `pssShmemKb` | {'int': 818} |
| `shmemKb` | {'int': 818} |
| `systemdProcesses` | {'int': 818} |
| `systemdPssKb` | {'int': 818} |
| `tmpfsDevShmKb` | {'int': 818} |
| `tmpfsOtherKb` | {'int': 818} |
| `tmpfsRunKb` | {'int': 818} |
| `tmpfsRunUserKb` | {'int': 818} |
| `tmpfsTailnetKb` | {'int': 818} |
| `tmpfsTotalUsedKb` | {'int': 818} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 818} |
| `boundedLogPssKb` | {'int': 818} |
| `boxNodeOtherPssKb` | {'int': 818} |
| `boxSystemPssKb` | {'int': 818} |
| `cookiePersistPssKb` | {'int': 818} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 818} |
| `desktopOtherPssKb` | {'int': 818} |
| `egressTunnelPssKb` | {'int': 818} |
| `execDaemonPrimaryPssKb` | {'int': 818} |
| `execDaemonWindowProcesses` | {'int': 818} |
| `execDaemonWindowPssKb` | {'int': 818} |
| `exitWatchPssKb` | {'int': 818} |
| `kind` | {'str': 818} |
| `memoryTuning` | {'bool': 818} |
| `memoryWatchPssKb` | {'int': 818} |
| `picomPssKb` | {'int': 818} |
| `playwrightServerPssKb` | {'int': 818} |
| `playwrightWorkerPssKb` | {'int': 818} |
| `sandHostPssKb` | {'int': 818} |
| `sessionSyncPssKb` | {'int': 818} |
| `storeFusePssKb` | {'int': 818} |
| `supervisorPssKb` | {'int': 818} |
| `systemdJournaldPssKb` | {'int': 818} |
| `systemdOtherPssKb` | {'int': 818} |
| `trustAnchorsPssKb` | {'int': 818} |
| `uaGovernorPssKb` | {'int': 818} |
| `unrecognizedNodeProcesses` | {'int': 818} |
| `unrecognizedNodePssKb` | {'int': 818} |
| `unrecognizedOtherPssKb` | {'int': 818} |
| `webBotAuthPssKb` | {'int': 818} |
| `websockifyPssKb` | {'int': 818} |
| `windowRouterPssKb` | {'int': 818} |
| `x11vncPssKb` | {'int': 818} |
| `xfcePanelPssKb` | {'int': 818} |
| `xfwm4PssKb` | {'int': 818} |
| `xvfbPssKb` | {'int': 818} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 163} |
| `kind` | {'str': 163} |
| `source` | {'str': 163} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=818 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
