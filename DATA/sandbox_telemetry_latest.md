# sandbox_telemetry_parse — 2026-12-31 20:18:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5136765 lines=7327
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3314 |
| `process_role_sample` | 3314 |
| `store_fuse_start` | 687 |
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
| `chromeBrowserPssKb` | {'int': 3314} |
| `chromeGpuPssKb` | {'int': 3314} |
| `chromeOtherPssKb` | {'int': 3314} |
| `chromeProcesses` | {'int': 3314} |
| `chromeProfiles` | {'int': 3314} |
| `chromeRendererMaxPssKb` | {'int': 3314} |
| `chromeRendererPssKb` | {'int': 3314} |
| `chromeRenderers` | {'int': 3314} |
| `chromeTabs` | {'int': 3314} |
| `chromeTabsProbedProfiles` | {'int': 3314} |
| `chromeUtilityPssKb` | {'int': 3314} |
| `desktopPssKb` | {'int': 3314} |
| `hostPssKb` | {'int': 3314} |
| `initMode` | {'str': 3314} |
| `kind` | {'str': 3314} |
| `memAvailableKb` | {'int': 3314} |
| `memTotalKb` | {'int': 3314} |
| `memoryTuning` | {'bool': 3314} |
| `otherPssKb` | {'int': 3314} |
| `processes` | {'int': 3314} |
| `pssFallbackProcesses` | {'int': 3314} |
| `pssShmemKb` | {'int': 3314} |
| `shmemKb` | {'int': 3314} |
| `systemdProcesses` | {'int': 3314} |
| `systemdPssKb` | {'int': 3314} |
| `tmpfsDevShmKb` | {'int': 3314} |
| `tmpfsOtherKb` | {'int': 3314} |
| `tmpfsRunKb` | {'int': 3314} |
| `tmpfsRunUserKb` | {'int': 3314} |
| `tmpfsTailnetKb` | {'int': 3314} |
| `tmpfsTotalUsedKb` | {'int': 3314} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3314} |
| `boundedLogPssKb` | {'int': 3314} |
| `boxNodeOtherPssKb` | {'int': 3314} |
| `boxSystemPssKb` | {'int': 3314} |
| `cookiePersistPssKb` | {'int': 3314} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3314} |
| `desktopOtherPssKb` | {'int': 3314} |
| `egressTunnelPssKb` | {'int': 3314} |
| `execDaemonPrimaryPssKb` | {'int': 3314} |
| `execDaemonWindowProcesses` | {'int': 3314} |
| `execDaemonWindowPssKb` | {'int': 3314} |
| `exitWatchPssKb` | {'int': 3314} |
| `kind` | {'str': 3314} |
| `memoryTuning` | {'bool': 3314} |
| `memoryWatchPssKb` | {'int': 3314} |
| `picomPssKb` | {'int': 3314} |
| `playwrightServerPssKb` | {'int': 3314} |
| `playwrightWorkerPssKb` | {'int': 3314} |
| `sandHostPssKb` | {'int': 3314} |
| `sessionSyncPssKb` | {'int': 3314} |
| `storeFusePssKb` | {'int': 3314} |
| `supervisorPssKb` | {'int': 3314} |
| `systemdJournaldPssKb` | {'int': 3314} |
| `systemdOtherPssKb` | {'int': 3314} |
| `trustAnchorsPssKb` | {'int': 3314} |
| `uaGovernorPssKb` | {'int': 3314} |
| `unrecognizedNodeProcesses` | {'int': 3314} |
| `unrecognizedNodePssKb` | {'int': 3314} |
| `unrecognizedOtherPssKb` | {'int': 3314} |
| `webBotAuthPssKb` | {'int': 3314} |
| `websockifyPssKb` | {'int': 3314} |
| `windowRouterPssKb` | {'int': 3314} |
| `x11vncPssKb` | {'int': 3314} |
| `xfcePanelPssKb` | {'int': 3314} |
| `xfwm4PssKb` | {'int': 3314} |
| `xvfbPssKb` | {'int': 3314} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 687} |
| `kind` | {'str': 687} |
| `source` | {'str': 687} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3314 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
