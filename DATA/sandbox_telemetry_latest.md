# sandbox_telemetry_parse — 2026-12-28 16:59:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=178736 lines=259
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 115 |
| `process_role_sample` | 115 |
| `store_fuse_start` | 21 |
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
| `chromeBrowserPssKb` | {'int': 115} |
| `chromeGpuPssKb` | {'int': 115} |
| `chromeOtherPssKb` | {'int': 115} |
| `chromeProcesses` | {'int': 115} |
| `chromeProfiles` | {'int': 115} |
| `chromeRendererMaxPssKb` | {'int': 115} |
| `chromeRendererPssKb` | {'int': 115} |
| `chromeRenderers` | {'int': 115} |
| `chromeTabs` | {'int': 115} |
| `chromeTabsProbedProfiles` | {'int': 115} |
| `chromeUtilityPssKb` | {'int': 115} |
| `desktopPssKb` | {'int': 115} |
| `hostPssKb` | {'int': 115} |
| `initMode` | {'str': 115} |
| `kind` | {'str': 115} |
| `memAvailableKb` | {'int': 115} |
| `memTotalKb` | {'int': 115} |
| `memoryTuning` | {'bool': 115} |
| `otherPssKb` | {'int': 115} |
| `processes` | {'int': 115} |
| `pssFallbackProcesses` | {'int': 115} |
| `pssShmemKb` | {'int': 115} |
| `shmemKb` | {'int': 115} |
| `systemdProcesses` | {'int': 115} |
| `systemdPssKb` | {'int': 115} |
| `tmpfsDevShmKb` | {'int': 115} |
| `tmpfsOtherKb` | {'int': 115} |
| `tmpfsRunKb` | {'int': 115} |
| `tmpfsRunUserKb` | {'int': 115} |
| `tmpfsTailnetKb` | {'int': 115} |
| `tmpfsTotalUsedKb` | {'int': 115} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 115} |
| `boundedLogPssKb` | {'int': 115} |
| `boxNodeOtherPssKb` | {'int': 115} |
| `boxSystemPssKb` | {'int': 115} |
| `cookiePersistPssKb` | {'int': 115} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 115} |
| `desktopOtherPssKb` | {'int': 115} |
| `egressTunnelPssKb` | {'int': 115} |
| `execDaemonPrimaryPssKb` | {'int': 115} |
| `execDaemonWindowProcesses` | {'int': 115} |
| `execDaemonWindowPssKb` | {'int': 115} |
| `exitWatchPssKb` | {'int': 115} |
| `kind` | {'str': 115} |
| `memoryTuning` | {'bool': 115} |
| `memoryWatchPssKb` | {'int': 115} |
| `picomPssKb` | {'int': 115} |
| `playwrightServerPssKb` | {'int': 115} |
| `playwrightWorkerPssKb` | {'int': 115} |
| `sandHostPssKb` | {'int': 115} |
| `sessionSyncPssKb` | {'int': 115} |
| `storeFusePssKb` | {'int': 115} |
| `supervisorPssKb` | {'int': 115} |
| `systemdJournaldPssKb` | {'int': 115} |
| `systemdOtherPssKb` | {'int': 115} |
| `trustAnchorsPssKb` | {'int': 115} |
| `uaGovernorPssKb` | {'int': 115} |
| `unrecognizedNodeProcesses` | {'int': 115} |
| `unrecognizedNodePssKb` | {'int': 115} |
| `unrecognizedOtherPssKb` | {'int': 115} |
| `webBotAuthPssKb` | {'int': 115} |
| `websockifyPssKb` | {'int': 115} |
| `windowRouterPssKb` | {'int': 115} |
| `x11vncPssKb` | {'int': 115} |
| `xfcePanelPssKb` | {'int': 115} |
| `xfwm4PssKb` | {'int': 115} |
| `xvfbPssKb` | {'int': 115} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 21} |
| `kind` | {'str': 21} |
| `source` | {'str': 21} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=115 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
