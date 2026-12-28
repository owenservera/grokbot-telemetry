# sandbox_telemetry_parse — 2026-12-28 14:52:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=40752 lines=62
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 26 |
| `process_role_sample` | 26 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `store_fuse_start` | 2 |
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
| `chromeBrowserPssKb` | {'int': 26} |
| `chromeGpuPssKb` | {'int': 26} |
| `chromeOtherPssKb` | {'int': 26} |
| `chromeProcesses` | {'int': 26} |
| `chromeProfiles` | {'int': 26} |
| `chromeRendererMaxPssKb` | {'int': 26} |
| `chromeRendererPssKb` | {'int': 26} |
| `chromeRenderers` | {'int': 26} |
| `chromeTabs` | {'int': 26} |
| `chromeTabsProbedProfiles` | {'int': 26} |
| `chromeUtilityPssKb` | {'int': 26} |
| `desktopPssKb` | {'int': 26} |
| `hostPssKb` | {'int': 26} |
| `initMode` | {'str': 26} |
| `kind` | {'str': 26} |
| `memAvailableKb` | {'int': 26} |
| `memTotalKb` | {'int': 26} |
| `memoryTuning` | {'bool': 26} |
| `otherPssKb` | {'int': 26} |
| `processes` | {'int': 26} |
| `pssFallbackProcesses` | {'int': 26} |
| `pssShmemKb` | {'int': 26} |
| `shmemKb` | {'int': 26} |
| `systemdProcesses` | {'int': 26} |
| `systemdPssKb` | {'int': 26} |
| `tmpfsDevShmKb` | {'int': 26} |
| `tmpfsOtherKb` | {'int': 26} |
| `tmpfsRunKb` | {'int': 26} |
| `tmpfsRunUserKb` | {'int': 26} |
| `tmpfsTailnetKb` | {'int': 26} |
| `tmpfsTotalUsedKb` | {'int': 26} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 26} |
| `boundedLogPssKb` | {'int': 26} |
| `boxNodeOtherPssKb` | {'int': 26} |
| `boxSystemPssKb` | {'int': 26} |
| `cookiePersistPssKb` | {'int': 26} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 26} |
| `desktopOtherPssKb` | {'int': 26} |
| `egressTunnelPssKb` | {'int': 26} |
| `execDaemonPrimaryPssKb` | {'int': 26} |
| `execDaemonWindowProcesses` | {'int': 26} |
| `execDaemonWindowPssKb` | {'int': 26} |
| `exitWatchPssKb` | {'int': 26} |
| `kind` | {'str': 26} |
| `memoryTuning` | {'bool': 26} |
| `memoryWatchPssKb` | {'int': 26} |
| `picomPssKb` | {'int': 26} |
| `playwrightServerPssKb` | {'int': 26} |
| `playwrightWorkerPssKb` | {'int': 26} |
| `sandHostPssKb` | {'int': 26} |
| `sessionSyncPssKb` | {'int': 26} |
| `storeFusePssKb` | {'int': 26} |
| `supervisorPssKb` | {'int': 26} |
| `systemdJournaldPssKb` | {'int': 26} |
| `systemdOtherPssKb` | {'int': 26} |
| `trustAnchorsPssKb` | {'int': 26} |
| `uaGovernorPssKb` | {'int': 26} |
| `unrecognizedNodeProcesses` | {'int': 26} |
| `unrecognizedNodePssKb` | {'int': 26} |
| `unrecognizedOtherPssKb` | {'int': 26} |
| `webBotAuthPssKb` | {'int': 26} |
| `websockifyPssKb` | {'int': 26} |
| `windowRouterPssKb` | {'int': 26} |
| `x11vncPssKb` | {'int': 26} |
| `xfcePanelPssKb` | {'int': 26} |
| `xfwm4PssKb` | {'int': 26} |
| `xvfbPssKb` | {'int': 26} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 2} |
| `kind` | {'str': 2} |
| `source` | {'str': 2} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=26 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
