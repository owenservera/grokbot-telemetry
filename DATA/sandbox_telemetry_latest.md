# sandbox_telemetry_parse — 2027-01-01 14:20:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6291343 lines=8992
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4058 |
| `process_role_sample` | 4058 |
| `store_fuse_start` | 864 |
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
| `chromeBrowserPssKb` | {'int': 4058} |
| `chromeGpuPssKb` | {'int': 4058} |
| `chromeOtherPssKb` | {'int': 4058} |
| `chromeProcesses` | {'int': 4058} |
| `chromeProfiles` | {'int': 4058} |
| `chromeRendererMaxPssKb` | {'int': 4058} |
| `chromeRendererPssKb` | {'int': 4058} |
| `chromeRenderers` | {'int': 4058} |
| `chromeTabs` | {'int': 4058} |
| `chromeTabsProbedProfiles` | {'int': 4058} |
| `chromeUtilityPssKb` | {'int': 4058} |
| `desktopPssKb` | {'int': 4058} |
| `hostPssKb` | {'int': 4058} |
| `initMode` | {'str': 4058} |
| `kind` | {'str': 4058} |
| `memAvailableKb` | {'int': 4058} |
| `memTotalKb` | {'int': 4058} |
| `memoryTuning` | {'bool': 4058} |
| `otherPssKb` | {'int': 4058} |
| `processes` | {'int': 4058} |
| `pssFallbackProcesses` | {'int': 4058} |
| `pssShmemKb` | {'int': 4058} |
| `shmemKb` | {'int': 4058} |
| `systemdProcesses` | {'int': 4058} |
| `systemdPssKb` | {'int': 4058} |
| `tmpfsDevShmKb` | {'int': 4058} |
| `tmpfsOtherKb` | {'int': 4058} |
| `tmpfsRunKb` | {'int': 4058} |
| `tmpfsRunUserKb` | {'int': 4058} |
| `tmpfsTailnetKb` | {'int': 4058} |
| `tmpfsTotalUsedKb` | {'int': 4058} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4058} |
| `boundedLogPssKb` | {'int': 4058} |
| `boxNodeOtherPssKb` | {'int': 4058} |
| `boxSystemPssKb` | {'int': 4058} |
| `cookiePersistPssKb` | {'int': 4058} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4058} |
| `desktopOtherPssKb` | {'int': 4058} |
| `egressTunnelPssKb` | {'int': 4058} |
| `execDaemonPrimaryPssKb` | {'int': 4058} |
| `execDaemonWindowProcesses` | {'int': 4058} |
| `execDaemonWindowPssKb` | {'int': 4058} |
| `exitWatchPssKb` | {'int': 4058} |
| `kind` | {'str': 4058} |
| `memoryTuning` | {'bool': 4058} |
| `memoryWatchPssKb` | {'int': 4058} |
| `picomPssKb` | {'int': 4058} |
| `playwrightServerPssKb` | {'int': 4058} |
| `playwrightWorkerPssKb` | {'int': 4058} |
| `sandHostPssKb` | {'int': 4058} |
| `sessionSyncPssKb` | {'int': 4058} |
| `storeFusePssKb` | {'int': 4058} |
| `supervisorPssKb` | {'int': 4058} |
| `systemdJournaldPssKb` | {'int': 4058} |
| `systemdOtherPssKb` | {'int': 4058} |
| `trustAnchorsPssKb` | {'int': 4058} |
| `uaGovernorPssKb` | {'int': 4058} |
| `unrecognizedNodeProcesses` | {'int': 4058} |
| `unrecognizedNodePssKb` | {'int': 4058} |
| `unrecognizedOtherPssKb` | {'int': 4058} |
| `webBotAuthPssKb` | {'int': 4058} |
| `websockifyPssKb` | {'int': 4058} |
| `windowRouterPssKb` | {'int': 4058} |
| `x11vncPssKb` | {'int': 4058} |
| `xfcePanelPssKb` | {'int': 4058} |
| `xfwm4PssKb` | {'int': 4058} |
| `xvfbPssKb` | {'int': 4058} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 864} |
| `kind` | {'str': 864} |
| `source` | {'str': 864} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4058 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
