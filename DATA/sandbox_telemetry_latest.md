# sandbox_telemetry_parse — 2026-12-29 11:45:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1446146 lines=2061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 933 |
| `process_role_sample` | 933 |
| `store_fuse_start` | 187 |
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
| `chromeBrowserPssKb` | {'int': 933} |
| `chromeGpuPssKb` | {'int': 933} |
| `chromeOtherPssKb` | {'int': 933} |
| `chromeProcesses` | {'int': 933} |
| `chromeProfiles` | {'int': 933} |
| `chromeRendererMaxPssKb` | {'int': 933} |
| `chromeRendererPssKb` | {'int': 933} |
| `chromeRenderers` | {'int': 933} |
| `chromeTabs` | {'int': 933} |
| `chromeTabsProbedProfiles` | {'int': 933} |
| `chromeUtilityPssKb` | {'int': 933} |
| `desktopPssKb` | {'int': 933} |
| `hostPssKb` | {'int': 933} |
| `initMode` | {'str': 933} |
| `kind` | {'str': 933} |
| `memAvailableKb` | {'int': 933} |
| `memTotalKb` | {'int': 933} |
| `memoryTuning` | {'bool': 933} |
| `otherPssKb` | {'int': 933} |
| `processes` | {'int': 933} |
| `pssFallbackProcesses` | {'int': 933} |
| `pssShmemKb` | {'int': 933} |
| `shmemKb` | {'int': 933} |
| `systemdProcesses` | {'int': 933} |
| `systemdPssKb` | {'int': 933} |
| `tmpfsDevShmKb` | {'int': 933} |
| `tmpfsOtherKb` | {'int': 933} |
| `tmpfsRunKb` | {'int': 933} |
| `tmpfsRunUserKb` | {'int': 933} |
| `tmpfsTailnetKb` | {'int': 933} |
| `tmpfsTotalUsedKb` | {'int': 933} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 933} |
| `boundedLogPssKb` | {'int': 933} |
| `boxNodeOtherPssKb` | {'int': 933} |
| `boxSystemPssKb` | {'int': 933} |
| `cookiePersistPssKb` | {'int': 933} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 933} |
| `desktopOtherPssKb` | {'int': 933} |
| `egressTunnelPssKb` | {'int': 933} |
| `execDaemonPrimaryPssKb` | {'int': 933} |
| `execDaemonWindowProcesses` | {'int': 933} |
| `execDaemonWindowPssKb` | {'int': 933} |
| `exitWatchPssKb` | {'int': 933} |
| `kind` | {'str': 933} |
| `memoryTuning` | {'bool': 933} |
| `memoryWatchPssKb` | {'int': 933} |
| `picomPssKb` | {'int': 933} |
| `playwrightServerPssKb` | {'int': 933} |
| `playwrightWorkerPssKb` | {'int': 933} |
| `sandHostPssKb` | {'int': 933} |
| `sessionSyncPssKb` | {'int': 933} |
| `storeFusePssKb` | {'int': 933} |
| `supervisorPssKb` | {'int': 933} |
| `systemdJournaldPssKb` | {'int': 933} |
| `systemdOtherPssKb` | {'int': 933} |
| `trustAnchorsPssKb` | {'int': 933} |
| `uaGovernorPssKb` | {'int': 933} |
| `unrecognizedNodeProcesses` | {'int': 933} |
| `unrecognizedNodePssKb` | {'int': 933} |
| `unrecognizedOtherPssKb` | {'int': 933} |
| `webBotAuthPssKb` | {'int': 933} |
| `websockifyPssKb` | {'int': 933} |
| `windowRouterPssKb` | {'int': 933} |
| `x11vncPssKb` | {'int': 933} |
| `xfcePanelPssKb` | {'int': 933} |
| `xfwm4PssKb` | {'int': 933} |
| `xvfbPssKb` | {'int': 933} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 187} |
| `kind` | {'str': 187} |
| `source` | {'str': 187} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=933 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
