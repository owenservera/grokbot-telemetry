# sandbox_telemetry_parse — 2026-12-31 02:34:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4008834 lines=5705
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2587 |
| `process_role_sample` | 2587 |
| `store_fuse_start` | 519 |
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
| `chromeBrowserPssKb` | {'int': 2587} |
| `chromeGpuPssKb` | {'int': 2587} |
| `chromeOtherPssKb` | {'int': 2587} |
| `chromeProcesses` | {'int': 2587} |
| `chromeProfiles` | {'int': 2587} |
| `chromeRendererMaxPssKb` | {'int': 2587} |
| `chromeRendererPssKb` | {'int': 2587} |
| `chromeRenderers` | {'int': 2587} |
| `chromeTabs` | {'int': 2587} |
| `chromeTabsProbedProfiles` | {'int': 2587} |
| `chromeUtilityPssKb` | {'int': 2587} |
| `desktopPssKb` | {'int': 2587} |
| `hostPssKb` | {'int': 2587} |
| `initMode` | {'str': 2587} |
| `kind` | {'str': 2587} |
| `memAvailableKb` | {'int': 2587} |
| `memTotalKb` | {'int': 2587} |
| `memoryTuning` | {'bool': 2587} |
| `otherPssKb` | {'int': 2587} |
| `processes` | {'int': 2587} |
| `pssFallbackProcesses` | {'int': 2587} |
| `pssShmemKb` | {'int': 2587} |
| `shmemKb` | {'int': 2587} |
| `systemdProcesses` | {'int': 2587} |
| `systemdPssKb` | {'int': 2587} |
| `tmpfsDevShmKb` | {'int': 2587} |
| `tmpfsOtherKb` | {'int': 2587} |
| `tmpfsRunKb` | {'int': 2587} |
| `tmpfsRunUserKb` | {'int': 2587} |
| `tmpfsTailnetKb` | {'int': 2587} |
| `tmpfsTotalUsedKb` | {'int': 2587} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2587} |
| `boundedLogPssKb` | {'int': 2587} |
| `boxNodeOtherPssKb` | {'int': 2587} |
| `boxSystemPssKb` | {'int': 2587} |
| `cookiePersistPssKb` | {'int': 2587} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2587} |
| `desktopOtherPssKb` | {'int': 2587} |
| `egressTunnelPssKb` | {'int': 2587} |
| `execDaemonPrimaryPssKb` | {'int': 2587} |
| `execDaemonWindowProcesses` | {'int': 2587} |
| `execDaemonWindowPssKb` | {'int': 2587} |
| `exitWatchPssKb` | {'int': 2587} |
| `kind` | {'str': 2587} |
| `memoryTuning` | {'bool': 2587} |
| `memoryWatchPssKb` | {'int': 2587} |
| `picomPssKb` | {'int': 2587} |
| `playwrightServerPssKb` | {'int': 2587} |
| `playwrightWorkerPssKb` | {'int': 2587} |
| `sandHostPssKb` | {'int': 2587} |
| `sessionSyncPssKb` | {'int': 2587} |
| `storeFusePssKb` | {'int': 2587} |
| `supervisorPssKb` | {'int': 2587} |
| `systemdJournaldPssKb` | {'int': 2587} |
| `systemdOtherPssKb` | {'int': 2587} |
| `trustAnchorsPssKb` | {'int': 2587} |
| `uaGovernorPssKb` | {'int': 2587} |
| `unrecognizedNodeProcesses` | {'int': 2587} |
| `unrecognizedNodePssKb` | {'int': 2587} |
| `unrecognizedOtherPssKb` | {'int': 2587} |
| `webBotAuthPssKb` | {'int': 2587} |
| `websockifyPssKb` | {'int': 2587} |
| `windowRouterPssKb` | {'int': 2587} |
| `x11vncPssKb` | {'int': 2587} |
| `xfcePanelPssKb` | {'int': 2587} |
| `xfwm4PssKb` | {'int': 2587} |
| `xvfbPssKb` | {'int': 2587} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 519} |
| `kind` | {'str': 519} |
| `source` | {'str': 519} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2587 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
