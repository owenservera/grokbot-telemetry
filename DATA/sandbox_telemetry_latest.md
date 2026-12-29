# sandbox_telemetry_parse — 2026-12-29 22:31:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2161335 lines=3072
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1395 |
| `process_role_sample` | 1395 |
| `store_fuse_start` | 274 |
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
| `chromeBrowserPssKb` | {'int': 1395} |
| `chromeGpuPssKb` | {'int': 1395} |
| `chromeOtherPssKb` | {'int': 1395} |
| `chromeProcesses` | {'int': 1395} |
| `chromeProfiles` | {'int': 1395} |
| `chromeRendererMaxPssKb` | {'int': 1395} |
| `chromeRendererPssKb` | {'int': 1395} |
| `chromeRenderers` | {'int': 1395} |
| `chromeTabs` | {'int': 1395} |
| `chromeTabsProbedProfiles` | {'int': 1395} |
| `chromeUtilityPssKb` | {'int': 1395} |
| `desktopPssKb` | {'int': 1395} |
| `hostPssKb` | {'int': 1395} |
| `initMode` | {'str': 1395} |
| `kind` | {'str': 1395} |
| `memAvailableKb` | {'int': 1395} |
| `memTotalKb` | {'int': 1395} |
| `memoryTuning` | {'bool': 1395} |
| `otherPssKb` | {'int': 1395} |
| `processes` | {'int': 1395} |
| `pssFallbackProcesses` | {'int': 1395} |
| `pssShmemKb` | {'int': 1395} |
| `shmemKb` | {'int': 1395} |
| `systemdProcesses` | {'int': 1395} |
| `systemdPssKb` | {'int': 1395} |
| `tmpfsDevShmKb` | {'int': 1395} |
| `tmpfsOtherKb` | {'int': 1395} |
| `tmpfsRunKb` | {'int': 1395} |
| `tmpfsRunUserKb` | {'int': 1395} |
| `tmpfsTailnetKb` | {'int': 1395} |
| `tmpfsTotalUsedKb` | {'int': 1395} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1395} |
| `boundedLogPssKb` | {'int': 1395} |
| `boxNodeOtherPssKb` | {'int': 1395} |
| `boxSystemPssKb` | {'int': 1395} |
| `cookiePersistPssKb` | {'int': 1395} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1395} |
| `desktopOtherPssKb` | {'int': 1395} |
| `egressTunnelPssKb` | {'int': 1395} |
| `execDaemonPrimaryPssKb` | {'int': 1395} |
| `execDaemonWindowProcesses` | {'int': 1395} |
| `execDaemonWindowPssKb` | {'int': 1395} |
| `exitWatchPssKb` | {'int': 1395} |
| `kind` | {'str': 1395} |
| `memoryTuning` | {'bool': 1395} |
| `memoryWatchPssKb` | {'int': 1395} |
| `picomPssKb` | {'int': 1395} |
| `playwrightServerPssKb` | {'int': 1395} |
| `playwrightWorkerPssKb` | {'int': 1395} |
| `sandHostPssKb` | {'int': 1395} |
| `sessionSyncPssKb` | {'int': 1395} |
| `storeFusePssKb` | {'int': 1395} |
| `supervisorPssKb` | {'int': 1395} |
| `systemdJournaldPssKb` | {'int': 1395} |
| `systemdOtherPssKb` | {'int': 1395} |
| `trustAnchorsPssKb` | {'int': 1395} |
| `uaGovernorPssKb` | {'int': 1395} |
| `unrecognizedNodeProcesses` | {'int': 1395} |
| `unrecognizedNodePssKb` | {'int': 1395} |
| `unrecognizedOtherPssKb` | {'int': 1395} |
| `webBotAuthPssKb` | {'int': 1395} |
| `websockifyPssKb` | {'int': 1395} |
| `windowRouterPssKb` | {'int': 1395} |
| `x11vncPssKb` | {'int': 1395} |
| `xfcePanelPssKb` | {'int': 1395} |
| `xfwm4PssKb` | {'int': 1395} |
| `xvfbPssKb` | {'int': 1395} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 274} |
| `kind` | {'str': 274} |
| `source` | {'str': 274} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1395 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
