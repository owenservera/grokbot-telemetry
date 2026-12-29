# sandbox_telemetry_parse — 2026-12-29 09:51:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1317374 lines=1875
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 850 |
| `process_role_sample` | 850 |
| `store_fuse_start` | 167 |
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
| `chromeBrowserPssKb` | {'int': 850} |
| `chromeGpuPssKb` | {'int': 850} |
| `chromeOtherPssKb` | {'int': 850} |
| `chromeProcesses` | {'int': 850} |
| `chromeProfiles` | {'int': 850} |
| `chromeRendererMaxPssKb` | {'int': 850} |
| `chromeRendererPssKb` | {'int': 850} |
| `chromeRenderers` | {'int': 850} |
| `chromeTabs` | {'int': 850} |
| `chromeTabsProbedProfiles` | {'int': 850} |
| `chromeUtilityPssKb` | {'int': 850} |
| `desktopPssKb` | {'int': 850} |
| `hostPssKb` | {'int': 850} |
| `initMode` | {'str': 850} |
| `kind` | {'str': 850} |
| `memAvailableKb` | {'int': 850} |
| `memTotalKb` | {'int': 850} |
| `memoryTuning` | {'bool': 850} |
| `otherPssKb` | {'int': 850} |
| `processes` | {'int': 850} |
| `pssFallbackProcesses` | {'int': 850} |
| `pssShmemKb` | {'int': 850} |
| `shmemKb` | {'int': 850} |
| `systemdProcesses` | {'int': 850} |
| `systemdPssKb` | {'int': 850} |
| `tmpfsDevShmKb` | {'int': 850} |
| `tmpfsOtherKb` | {'int': 850} |
| `tmpfsRunKb` | {'int': 850} |
| `tmpfsRunUserKb` | {'int': 850} |
| `tmpfsTailnetKb` | {'int': 850} |
| `tmpfsTotalUsedKb` | {'int': 850} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 850} |
| `boundedLogPssKb` | {'int': 850} |
| `boxNodeOtherPssKb` | {'int': 850} |
| `boxSystemPssKb` | {'int': 850} |
| `cookiePersistPssKb` | {'int': 850} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 850} |
| `desktopOtherPssKb` | {'int': 850} |
| `egressTunnelPssKb` | {'int': 850} |
| `execDaemonPrimaryPssKb` | {'int': 850} |
| `execDaemonWindowProcesses` | {'int': 850} |
| `execDaemonWindowPssKb` | {'int': 850} |
| `exitWatchPssKb` | {'int': 850} |
| `kind` | {'str': 850} |
| `memoryTuning` | {'bool': 850} |
| `memoryWatchPssKb` | {'int': 850} |
| `picomPssKb` | {'int': 850} |
| `playwrightServerPssKb` | {'int': 850} |
| `playwrightWorkerPssKb` | {'int': 850} |
| `sandHostPssKb` | {'int': 850} |
| `sessionSyncPssKb` | {'int': 850} |
| `storeFusePssKb` | {'int': 850} |
| `supervisorPssKb` | {'int': 850} |
| `systemdJournaldPssKb` | {'int': 850} |
| `systemdOtherPssKb` | {'int': 850} |
| `trustAnchorsPssKb` | {'int': 850} |
| `uaGovernorPssKb` | {'int': 850} |
| `unrecognizedNodeProcesses` | {'int': 850} |
| `unrecognizedNodePssKb` | {'int': 850} |
| `unrecognizedOtherPssKb` | {'int': 850} |
| `webBotAuthPssKb` | {'int': 850} |
| `websockifyPssKb` | {'int': 850} |
| `windowRouterPssKb` | {'int': 850} |
| `x11vncPssKb` | {'int': 850} |
| `xfcePanelPssKb` | {'int': 850} |
| `xfwm4PssKb` | {'int': 850} |
| `xvfbPssKb` | {'int': 850} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 167} |
| `kind` | {'str': 167} |
| `source` | {'str': 167} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=850 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
