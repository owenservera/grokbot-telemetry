# sandbox_telemetry_parse — 2026-12-28 14:23:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3752 lines=13
## kind counts
| kind | count |
|------|------:|
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `memory_sample` | 2 |
| `process_role_sample` | 2 |
| `host_boot_fetch` | 1 |
| `store_fuse_start` | 1 |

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
| `chromeBrowserPssKb` | {'int': 2} |
| `chromeGpuPssKb` | {'int': 2} |
| `chromeOtherPssKb` | {'int': 2} |
| `chromeProcesses` | {'int': 2} |
| `chromeProfiles` | {'int': 2} |
| `chromeRendererMaxPssKb` | {'int': 2} |
| `chromeRendererPssKb` | {'int': 2} |
| `chromeRenderers` | {'int': 2} |
| `chromeTabs` | {'int': 2} |
| `chromeTabsProbedProfiles` | {'int': 2} |
| `chromeUtilityPssKb` | {'int': 2} |
| `desktopPssKb` | {'int': 2} |
| `hostPssKb` | {'int': 2} |
| `initMode` | {'str': 2} |
| `kind` | {'str': 2} |
| `memAvailableKb` | {'int': 2} |
| `memTotalKb` | {'int': 2} |
| `memoryTuning` | {'bool': 2} |
| `otherPssKb` | {'int': 2} |
| `processes` | {'int': 2} |
| `pssFallbackProcesses` | {'int': 2} |
| `pssShmemKb` | {'int': 2} |
| `shmemKb` | {'int': 2} |
| `systemdProcesses` | {'int': 2} |
| `systemdPssKb` | {'int': 2} |
| `tmpfsDevShmKb` | {'int': 2} |
| `tmpfsOtherKb` | {'int': 2} |
| `tmpfsRunKb` | {'int': 2} |
| `tmpfsRunUserKb` | {'int': 2} |
| `tmpfsTailnetKb` | {'int': 2} |
| `tmpfsTotalUsedKb` | {'int': 2} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2} |
| `boundedLogPssKb` | {'int': 2} |
| `boxNodeOtherPssKb` | {'int': 2} |
| `boxSystemPssKb` | {'int': 2} |
| `cookiePersistPssKb` | {'int': 2} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2} |
| `desktopOtherPssKb` | {'int': 2} |
| `egressTunnelPssKb` | {'int': 2} |
| `execDaemonPrimaryPssKb` | {'int': 2} |
| `execDaemonWindowProcesses` | {'int': 2} |
| `execDaemonWindowPssKb` | {'int': 2} |
| `exitWatchPssKb` | {'int': 2} |
| `kind` | {'str': 2} |
| `memoryTuning` | {'bool': 2} |
| `memoryWatchPssKb` | {'int': 2} |
| `picomPssKb` | {'int': 2} |
| `playwrightServerPssKb` | {'int': 2} |
| `playwrightWorkerPssKb` | {'int': 2} |
| `sandHostPssKb` | {'int': 2} |
| `sessionSyncPssKb` | {'int': 2} |
| `storeFusePssKb` | {'int': 2} |
| `supervisorPssKb` | {'int': 2} |
| `systemdJournaldPssKb` | {'int': 2} |
| `systemdOtherPssKb` | {'int': 2} |
| `trustAnchorsPssKb` | {'int': 2} |
| `uaGovernorPssKb` | {'int': 2} |
| `unrecognizedNodeProcesses` | {'int': 2} |
| `unrecognizedNodePssKb` | {'int': 2} |
| `unrecognizedOtherPssKb` | {'int': 2} |
| `webBotAuthPssKb` | {'int': 2} |
| `websockifyPssKb` | {'int': 2} |
| `windowRouterPssKb` | {'int': 2} |
| `x11vncPssKb` | {'int': 2} |
| `xfcePanelPssKb` | {'int': 2} |
| `xfwm4PssKb` | {'int': 2} |
| `xvfbPssKb` | {'int': 2} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1} |
| `kind` | {'str': 1} |
| `source` | {'str': 1} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
