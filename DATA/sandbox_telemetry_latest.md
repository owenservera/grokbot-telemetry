# sandbox_telemetry_parse — 2027-01-01 20:30:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6693058 lines=9568
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4317 |
| `process_role_sample` | 4317 |
| `store_fuse_start` | 922 |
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
| `chromeBrowserPssKb` | {'int': 4317} |
| `chromeGpuPssKb` | {'int': 4317} |
| `chromeOtherPssKb` | {'int': 4317} |
| `chromeProcesses` | {'int': 4317} |
| `chromeProfiles` | {'int': 4317} |
| `chromeRendererMaxPssKb` | {'int': 4317} |
| `chromeRendererPssKb` | {'int': 4317} |
| `chromeRenderers` | {'int': 4317} |
| `chromeTabs` | {'int': 4317} |
| `chromeTabsProbedProfiles` | {'int': 4317} |
| `chromeUtilityPssKb` | {'int': 4317} |
| `desktopPssKb` | {'int': 4317} |
| `hostPssKb` | {'int': 4317} |
| `initMode` | {'str': 4317} |
| `kind` | {'str': 4317} |
| `memAvailableKb` | {'int': 4317} |
| `memTotalKb` | {'int': 4317} |
| `memoryTuning` | {'bool': 4317} |
| `otherPssKb` | {'int': 4317} |
| `processes` | {'int': 4317} |
| `pssFallbackProcesses` | {'int': 4317} |
| `pssShmemKb` | {'int': 4317} |
| `shmemKb` | {'int': 4317} |
| `systemdProcesses` | {'int': 4317} |
| `systemdPssKb` | {'int': 4317} |
| `tmpfsDevShmKb` | {'int': 4317} |
| `tmpfsOtherKb` | {'int': 4317} |
| `tmpfsRunKb` | {'int': 4317} |
| `tmpfsRunUserKb` | {'int': 4317} |
| `tmpfsTailnetKb` | {'int': 4317} |
| `tmpfsTotalUsedKb` | {'int': 4317} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4317} |
| `boundedLogPssKb` | {'int': 4317} |
| `boxNodeOtherPssKb` | {'int': 4317} |
| `boxSystemPssKb` | {'int': 4317} |
| `cookiePersistPssKb` | {'int': 4317} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4317} |
| `desktopOtherPssKb` | {'int': 4317} |
| `egressTunnelPssKb` | {'int': 4317} |
| `execDaemonPrimaryPssKb` | {'int': 4317} |
| `execDaemonWindowProcesses` | {'int': 4317} |
| `execDaemonWindowPssKb` | {'int': 4317} |
| `exitWatchPssKb` | {'int': 4317} |
| `kind` | {'str': 4317} |
| `memoryTuning` | {'bool': 4317} |
| `memoryWatchPssKb` | {'int': 4317} |
| `picomPssKb` | {'int': 4317} |
| `playwrightServerPssKb` | {'int': 4317} |
| `playwrightWorkerPssKb` | {'int': 4317} |
| `sandHostPssKb` | {'int': 4317} |
| `sessionSyncPssKb` | {'int': 4317} |
| `storeFusePssKb` | {'int': 4317} |
| `supervisorPssKb` | {'int': 4317} |
| `systemdJournaldPssKb` | {'int': 4317} |
| `systemdOtherPssKb` | {'int': 4317} |
| `trustAnchorsPssKb` | {'int': 4317} |
| `uaGovernorPssKb` | {'int': 4317} |
| `unrecognizedNodeProcesses` | {'int': 4317} |
| `unrecognizedNodePssKb` | {'int': 4317} |
| `unrecognizedOtherPssKb` | {'int': 4317} |
| `webBotAuthPssKb` | {'int': 4317} |
| `websockifyPssKb` | {'int': 4317} |
| `windowRouterPssKb` | {'int': 4317} |
| `x11vncPssKb` | {'int': 4317} |
| `xfcePanelPssKb` | {'int': 4317} |
| `xfwm4PssKb` | {'int': 4317} |
| `xvfbPssKb` | {'int': 4317} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 922} |
| `kind` | {'str': 922} |
| `source` | {'str': 922} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4317 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
