# sandbox_telemetry_parse — 2026-12-29 04:02:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=926116 lines=1327
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 597 |
| `process_role_sample` | 597 |
| `store_fuse_start` | 125 |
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
| `chromeBrowserPssKb` | {'int': 597} |
| `chromeGpuPssKb` | {'int': 597} |
| `chromeOtherPssKb` | {'int': 597} |
| `chromeProcesses` | {'int': 597} |
| `chromeProfiles` | {'int': 597} |
| `chromeRendererMaxPssKb` | {'int': 597} |
| `chromeRendererPssKb` | {'int': 597} |
| `chromeRenderers` | {'int': 597} |
| `chromeTabs` | {'int': 597} |
| `chromeTabsProbedProfiles` | {'int': 597} |
| `chromeUtilityPssKb` | {'int': 597} |
| `desktopPssKb` | {'int': 597} |
| `hostPssKb` | {'int': 597} |
| `initMode` | {'str': 597} |
| `kind` | {'str': 597} |
| `memAvailableKb` | {'int': 597} |
| `memTotalKb` | {'int': 597} |
| `memoryTuning` | {'bool': 597} |
| `otherPssKb` | {'int': 597} |
| `processes` | {'int': 597} |
| `pssFallbackProcesses` | {'int': 597} |
| `pssShmemKb` | {'int': 597} |
| `shmemKb` | {'int': 597} |
| `systemdProcesses` | {'int': 597} |
| `systemdPssKb` | {'int': 597} |
| `tmpfsDevShmKb` | {'int': 597} |
| `tmpfsOtherKb` | {'int': 597} |
| `tmpfsRunKb` | {'int': 597} |
| `tmpfsRunUserKb` | {'int': 597} |
| `tmpfsTailnetKb` | {'int': 597} |
| `tmpfsTotalUsedKb` | {'int': 597} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 597} |
| `boundedLogPssKb` | {'int': 597} |
| `boxNodeOtherPssKb` | {'int': 597} |
| `boxSystemPssKb` | {'int': 597} |
| `cookiePersistPssKb` | {'int': 597} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 597} |
| `desktopOtherPssKb` | {'int': 597} |
| `egressTunnelPssKb` | {'int': 597} |
| `execDaemonPrimaryPssKb` | {'int': 597} |
| `execDaemonWindowProcesses` | {'int': 597} |
| `execDaemonWindowPssKb` | {'int': 597} |
| `exitWatchPssKb` | {'int': 597} |
| `kind` | {'str': 597} |
| `memoryTuning` | {'bool': 597} |
| `memoryWatchPssKb` | {'int': 597} |
| `picomPssKb` | {'int': 597} |
| `playwrightServerPssKb` | {'int': 597} |
| `playwrightWorkerPssKb` | {'int': 597} |
| `sandHostPssKb` | {'int': 597} |
| `sessionSyncPssKb` | {'int': 597} |
| `storeFusePssKb` | {'int': 597} |
| `supervisorPssKb` | {'int': 597} |
| `systemdJournaldPssKb` | {'int': 597} |
| `systemdOtherPssKb` | {'int': 597} |
| `trustAnchorsPssKb` | {'int': 597} |
| `uaGovernorPssKb` | {'int': 597} |
| `unrecognizedNodeProcesses` | {'int': 597} |
| `unrecognizedNodePssKb` | {'int': 597} |
| `unrecognizedOtherPssKb` | {'int': 597} |
| `webBotAuthPssKb` | {'int': 597} |
| `websockifyPssKb` | {'int': 597} |
| `windowRouterPssKb` | {'int': 597} |
| `x11vncPssKb` | {'int': 597} |
| `xfcePanelPssKb` | {'int': 597} |
| `xfwm4PssKb` | {'int': 597} |
| `xvfbPssKb` | {'int': 597} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 125} |
| `kind` | {'str': 125} |
| `source` | {'str': 125} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=597 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
