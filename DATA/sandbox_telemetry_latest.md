# sandbox_telemetry_parse — 2026-12-28 15:39:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=88933 lines=132
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 57 |
| `process_role_sample` | 57 |
| `store_fuse_start` | 10 |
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
| `chromeBrowserPssKb` | {'int': 57} |
| `chromeGpuPssKb` | {'int': 57} |
| `chromeOtherPssKb` | {'int': 57} |
| `chromeProcesses` | {'int': 57} |
| `chromeProfiles` | {'int': 57} |
| `chromeRendererMaxPssKb` | {'int': 57} |
| `chromeRendererPssKb` | {'int': 57} |
| `chromeRenderers` | {'int': 57} |
| `chromeTabs` | {'int': 57} |
| `chromeTabsProbedProfiles` | {'int': 57} |
| `chromeUtilityPssKb` | {'int': 57} |
| `desktopPssKb` | {'int': 57} |
| `hostPssKb` | {'int': 57} |
| `initMode` | {'str': 57} |
| `kind` | {'str': 57} |
| `memAvailableKb` | {'int': 57} |
| `memTotalKb` | {'int': 57} |
| `memoryTuning` | {'bool': 57} |
| `otherPssKb` | {'int': 57} |
| `processes` | {'int': 57} |
| `pssFallbackProcesses` | {'int': 57} |
| `pssShmemKb` | {'int': 57} |
| `shmemKb` | {'int': 57} |
| `systemdProcesses` | {'int': 57} |
| `systemdPssKb` | {'int': 57} |
| `tmpfsDevShmKb` | {'int': 57} |
| `tmpfsOtherKb` | {'int': 57} |
| `tmpfsRunKb` | {'int': 57} |
| `tmpfsRunUserKb` | {'int': 57} |
| `tmpfsTailnetKb` | {'int': 57} |
| `tmpfsTotalUsedKb` | {'int': 57} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 57} |
| `boundedLogPssKb` | {'int': 57} |
| `boxNodeOtherPssKb` | {'int': 57} |
| `boxSystemPssKb` | {'int': 57} |
| `cookiePersistPssKb` | {'int': 57} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 57} |
| `desktopOtherPssKb` | {'int': 57} |
| `egressTunnelPssKb` | {'int': 57} |
| `execDaemonPrimaryPssKb` | {'int': 57} |
| `execDaemonWindowProcesses` | {'int': 57} |
| `execDaemonWindowPssKb` | {'int': 57} |
| `exitWatchPssKb` | {'int': 57} |
| `kind` | {'str': 57} |
| `memoryTuning` | {'bool': 57} |
| `memoryWatchPssKb` | {'int': 57} |
| `picomPssKb` | {'int': 57} |
| `playwrightServerPssKb` | {'int': 57} |
| `playwrightWorkerPssKb` | {'int': 57} |
| `sandHostPssKb` | {'int': 57} |
| `sessionSyncPssKb` | {'int': 57} |
| `storeFusePssKb` | {'int': 57} |
| `supervisorPssKb` | {'int': 57} |
| `systemdJournaldPssKb` | {'int': 57} |
| `systemdOtherPssKb` | {'int': 57} |
| `trustAnchorsPssKb` | {'int': 57} |
| `uaGovernorPssKb` | {'int': 57} |
| `unrecognizedNodeProcesses` | {'int': 57} |
| `unrecognizedNodePssKb` | {'int': 57} |
| `unrecognizedOtherPssKb` | {'int': 57} |
| `webBotAuthPssKb` | {'int': 57} |
| `websockifyPssKb` | {'int': 57} |
| `windowRouterPssKb` | {'int': 57} |
| `x11vncPssKb` | {'int': 57} |
| `xfcePanelPssKb` | {'int': 57} |
| `xfwm4PssKb` | {'int': 57} |
| `xvfbPssKb` | {'int': 57} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 10} |
| `kind` | {'str': 10} |
| `source` | {'str': 10} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=57 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
