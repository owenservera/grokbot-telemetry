# sandbox_telemetry_parse — 2027-01-01 06:54:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5825652 lines=8319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3758 |
| `process_role_sample` | 3758 |
| `store_fuse_start` | 791 |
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
| `chromeBrowserPssKb` | {'int': 3758} |
| `chromeGpuPssKb` | {'int': 3758} |
| `chromeOtherPssKb` | {'int': 3758} |
| `chromeProcesses` | {'int': 3758} |
| `chromeProfiles` | {'int': 3758} |
| `chromeRendererMaxPssKb` | {'int': 3758} |
| `chromeRendererPssKb` | {'int': 3758} |
| `chromeRenderers` | {'int': 3758} |
| `chromeTabs` | {'int': 3758} |
| `chromeTabsProbedProfiles` | {'int': 3758} |
| `chromeUtilityPssKb` | {'int': 3758} |
| `desktopPssKb` | {'int': 3758} |
| `hostPssKb` | {'int': 3758} |
| `initMode` | {'str': 3758} |
| `kind` | {'str': 3758} |
| `memAvailableKb` | {'int': 3758} |
| `memTotalKb` | {'int': 3758} |
| `memoryTuning` | {'bool': 3758} |
| `otherPssKb` | {'int': 3758} |
| `processes` | {'int': 3758} |
| `pssFallbackProcesses` | {'int': 3758} |
| `pssShmemKb` | {'int': 3758} |
| `shmemKb` | {'int': 3758} |
| `systemdProcesses` | {'int': 3758} |
| `systemdPssKb` | {'int': 3758} |
| `tmpfsDevShmKb` | {'int': 3758} |
| `tmpfsOtherKb` | {'int': 3758} |
| `tmpfsRunKb` | {'int': 3758} |
| `tmpfsRunUserKb` | {'int': 3758} |
| `tmpfsTailnetKb` | {'int': 3758} |
| `tmpfsTotalUsedKb` | {'int': 3758} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3758} |
| `boundedLogPssKb` | {'int': 3758} |
| `boxNodeOtherPssKb` | {'int': 3758} |
| `boxSystemPssKb` | {'int': 3758} |
| `cookiePersistPssKb` | {'int': 3758} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3758} |
| `desktopOtherPssKb` | {'int': 3758} |
| `egressTunnelPssKb` | {'int': 3758} |
| `execDaemonPrimaryPssKb` | {'int': 3758} |
| `execDaemonWindowProcesses` | {'int': 3758} |
| `execDaemonWindowPssKb` | {'int': 3758} |
| `exitWatchPssKb` | {'int': 3758} |
| `kind` | {'str': 3758} |
| `memoryTuning` | {'bool': 3758} |
| `memoryWatchPssKb` | {'int': 3758} |
| `picomPssKb` | {'int': 3758} |
| `playwrightServerPssKb` | {'int': 3758} |
| `playwrightWorkerPssKb` | {'int': 3758} |
| `sandHostPssKb` | {'int': 3758} |
| `sessionSyncPssKb` | {'int': 3758} |
| `storeFusePssKb` | {'int': 3758} |
| `supervisorPssKb` | {'int': 3758} |
| `systemdJournaldPssKb` | {'int': 3758} |
| `systemdOtherPssKb` | {'int': 3758} |
| `trustAnchorsPssKb` | {'int': 3758} |
| `uaGovernorPssKb` | {'int': 3758} |
| `unrecognizedNodeProcesses` | {'int': 3758} |
| `unrecognizedNodePssKb` | {'int': 3758} |
| `unrecognizedOtherPssKb` | {'int': 3758} |
| `webBotAuthPssKb` | {'int': 3758} |
| `websockifyPssKb` | {'int': 3758} |
| `windowRouterPssKb` | {'int': 3758} |
| `x11vncPssKb` | {'int': 3758} |
| `xfcePanelPssKb` | {'int': 3758} |
| `xfwm4PssKb` | {'int': 3758} |
| `xvfbPssKb` | {'int': 3758} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 791} |
| `kind` | {'str': 791} |
| `source` | {'str': 791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3758 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
