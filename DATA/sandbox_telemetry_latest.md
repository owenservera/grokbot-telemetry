# sandbox_telemetry_parse — 2026-12-30 18:33:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3485816 lines=4952
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2250 |
| `process_role_sample` | 2250 |
| `store_fuse_start` | 444 |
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
| `chromeBrowserPssKb` | {'int': 2250} |
| `chromeGpuPssKb` | {'int': 2250} |
| `chromeOtherPssKb` | {'int': 2250} |
| `chromeProcesses` | {'int': 2250} |
| `chromeProfiles` | {'int': 2250} |
| `chromeRendererMaxPssKb` | {'int': 2250} |
| `chromeRendererPssKb` | {'int': 2250} |
| `chromeRenderers` | {'int': 2250} |
| `chromeTabs` | {'int': 2250} |
| `chromeTabsProbedProfiles` | {'int': 2250} |
| `chromeUtilityPssKb` | {'int': 2250} |
| `desktopPssKb` | {'int': 2250} |
| `hostPssKb` | {'int': 2250} |
| `initMode` | {'str': 2250} |
| `kind` | {'str': 2250} |
| `memAvailableKb` | {'int': 2250} |
| `memTotalKb` | {'int': 2250} |
| `memoryTuning` | {'bool': 2250} |
| `otherPssKb` | {'int': 2250} |
| `processes` | {'int': 2250} |
| `pssFallbackProcesses` | {'int': 2250} |
| `pssShmemKb` | {'int': 2250} |
| `shmemKb` | {'int': 2250} |
| `systemdProcesses` | {'int': 2250} |
| `systemdPssKb` | {'int': 2250} |
| `tmpfsDevShmKb` | {'int': 2250} |
| `tmpfsOtherKb` | {'int': 2250} |
| `tmpfsRunKb` | {'int': 2250} |
| `tmpfsRunUserKb` | {'int': 2250} |
| `tmpfsTailnetKb` | {'int': 2250} |
| `tmpfsTotalUsedKb` | {'int': 2250} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2250} |
| `boundedLogPssKb` | {'int': 2250} |
| `boxNodeOtherPssKb` | {'int': 2250} |
| `boxSystemPssKb` | {'int': 2250} |
| `cookiePersistPssKb` | {'int': 2250} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2250} |
| `desktopOtherPssKb` | {'int': 2250} |
| `egressTunnelPssKb` | {'int': 2250} |
| `execDaemonPrimaryPssKb` | {'int': 2250} |
| `execDaemonWindowProcesses` | {'int': 2250} |
| `execDaemonWindowPssKb` | {'int': 2250} |
| `exitWatchPssKb` | {'int': 2250} |
| `kind` | {'str': 2250} |
| `memoryTuning` | {'bool': 2250} |
| `memoryWatchPssKb` | {'int': 2250} |
| `picomPssKb` | {'int': 2250} |
| `playwrightServerPssKb` | {'int': 2250} |
| `playwrightWorkerPssKb` | {'int': 2250} |
| `sandHostPssKb` | {'int': 2250} |
| `sessionSyncPssKb` | {'int': 2250} |
| `storeFusePssKb` | {'int': 2250} |
| `supervisorPssKb` | {'int': 2250} |
| `systemdJournaldPssKb` | {'int': 2250} |
| `systemdOtherPssKb` | {'int': 2250} |
| `trustAnchorsPssKb` | {'int': 2250} |
| `uaGovernorPssKb` | {'int': 2250} |
| `unrecognizedNodeProcesses` | {'int': 2250} |
| `unrecognizedNodePssKb` | {'int': 2250} |
| `unrecognizedOtherPssKb` | {'int': 2250} |
| `webBotAuthPssKb` | {'int': 2250} |
| `websockifyPssKb` | {'int': 2250} |
| `windowRouterPssKb` | {'int': 2250} |
| `x11vncPssKb` | {'int': 2250} |
| `xfcePanelPssKb` | {'int': 2250} |
| `xfwm4PssKb` | {'int': 2250} |
| `xvfbPssKb` | {'int': 2250} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 444} |
| `kind` | {'str': 444} |
| `source` | {'str': 444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2250 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
