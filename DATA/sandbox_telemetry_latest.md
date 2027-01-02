# sandbox_telemetry_parse — 2027-01-02 02:20:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7078509 lines=10112
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4566 |
| `process_role_sample` | 4566 |
| `store_fuse_start` | 968 |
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
| `chromeBrowserPssKb` | {'int': 4566} |
| `chromeGpuPssKb` | {'int': 4566} |
| `chromeOtherPssKb` | {'int': 4566} |
| `chromeProcesses` | {'int': 4566} |
| `chromeProfiles` | {'int': 4566} |
| `chromeRendererMaxPssKb` | {'int': 4566} |
| `chromeRendererPssKb` | {'int': 4566} |
| `chromeRenderers` | {'int': 4566} |
| `chromeTabs` | {'int': 4566} |
| `chromeTabsProbedProfiles` | {'int': 4566} |
| `chromeUtilityPssKb` | {'int': 4566} |
| `desktopPssKb` | {'int': 4566} |
| `hostPssKb` | {'int': 4566} |
| `initMode` | {'str': 4566} |
| `kind` | {'str': 4566} |
| `memAvailableKb` | {'int': 4566} |
| `memTotalKb` | {'int': 4566} |
| `memoryTuning` | {'bool': 4566} |
| `otherPssKb` | {'int': 4566} |
| `processes` | {'int': 4566} |
| `pssFallbackProcesses` | {'int': 4566} |
| `pssShmemKb` | {'int': 4566} |
| `shmemKb` | {'int': 4566} |
| `systemdProcesses` | {'int': 4566} |
| `systemdPssKb` | {'int': 4566} |
| `tmpfsDevShmKb` | {'int': 4566} |
| `tmpfsOtherKb` | {'int': 4566} |
| `tmpfsRunKb` | {'int': 4566} |
| `tmpfsRunUserKb` | {'int': 4566} |
| `tmpfsTailnetKb` | {'int': 4566} |
| `tmpfsTotalUsedKb` | {'int': 4566} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4566} |
| `boundedLogPssKb` | {'int': 4566} |
| `boxNodeOtherPssKb` | {'int': 4566} |
| `boxSystemPssKb` | {'int': 4566} |
| `cookiePersistPssKb` | {'int': 4566} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4566} |
| `desktopOtherPssKb` | {'int': 4566} |
| `egressTunnelPssKb` | {'int': 4566} |
| `execDaemonPrimaryPssKb` | {'int': 4566} |
| `execDaemonWindowProcesses` | {'int': 4566} |
| `execDaemonWindowPssKb` | {'int': 4566} |
| `exitWatchPssKb` | {'int': 4566} |
| `kind` | {'str': 4566} |
| `memoryTuning` | {'bool': 4566} |
| `memoryWatchPssKb` | {'int': 4566} |
| `picomPssKb` | {'int': 4566} |
| `playwrightServerPssKb` | {'int': 4566} |
| `playwrightWorkerPssKb` | {'int': 4566} |
| `sandHostPssKb` | {'int': 4566} |
| `sessionSyncPssKb` | {'int': 4566} |
| `storeFusePssKb` | {'int': 4566} |
| `supervisorPssKb` | {'int': 4566} |
| `systemdJournaldPssKb` | {'int': 4566} |
| `systemdOtherPssKb` | {'int': 4566} |
| `trustAnchorsPssKb` | {'int': 4566} |
| `uaGovernorPssKb` | {'int': 4566} |
| `unrecognizedNodeProcesses` | {'int': 4566} |
| `unrecognizedNodePssKb` | {'int': 4566} |
| `unrecognizedOtherPssKb` | {'int': 4566} |
| `webBotAuthPssKb` | {'int': 4566} |
| `websockifyPssKb` | {'int': 4566} |
| `windowRouterPssKb` | {'int': 4566} |
| `x11vncPssKb` | {'int': 4566} |
| `xfcePanelPssKb` | {'int': 4566} |
| `xfwm4PssKb` | {'int': 4566} |
| `xvfbPssKb` | {'int': 4566} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 968} |
| `kind` | {'str': 968} |
| `source` | {'str': 968} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4566 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
