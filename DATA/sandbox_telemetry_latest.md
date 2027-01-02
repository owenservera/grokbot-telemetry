# sandbox_telemetry_parse — 2027-01-02 08:44:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7489564 lines=10701
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4831 |
| `process_role_sample` | 4831 |
| `store_fuse_start` | 1027 |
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
| `chromeBrowserPssKb` | {'int': 4831} |
| `chromeGpuPssKb` | {'int': 4831} |
| `chromeOtherPssKb` | {'int': 4831} |
| `chromeProcesses` | {'int': 4831} |
| `chromeProfiles` | {'int': 4831} |
| `chromeRendererMaxPssKb` | {'int': 4831} |
| `chromeRendererPssKb` | {'int': 4831} |
| `chromeRenderers` | {'int': 4831} |
| `chromeTabs` | {'int': 4831} |
| `chromeTabsProbedProfiles` | {'int': 4831} |
| `chromeUtilityPssKb` | {'int': 4831} |
| `desktopPssKb` | {'int': 4831} |
| `hostPssKb` | {'int': 4831} |
| `initMode` | {'str': 4831} |
| `kind` | {'str': 4831} |
| `memAvailableKb` | {'int': 4831} |
| `memTotalKb` | {'int': 4831} |
| `memoryTuning` | {'bool': 4831} |
| `otherPssKb` | {'int': 4831} |
| `processes` | {'int': 4831} |
| `pssFallbackProcesses` | {'int': 4831} |
| `pssShmemKb` | {'int': 4831} |
| `shmemKb` | {'int': 4831} |
| `systemdProcesses` | {'int': 4831} |
| `systemdPssKb` | {'int': 4831} |
| `tmpfsDevShmKb` | {'int': 4831} |
| `tmpfsOtherKb` | {'int': 4831} |
| `tmpfsRunKb` | {'int': 4831} |
| `tmpfsRunUserKb` | {'int': 4831} |
| `tmpfsTailnetKb` | {'int': 4831} |
| `tmpfsTotalUsedKb` | {'int': 4831} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4831} |
| `boundedLogPssKb` | {'int': 4831} |
| `boxNodeOtherPssKb` | {'int': 4831} |
| `boxSystemPssKb` | {'int': 4831} |
| `cookiePersistPssKb` | {'int': 4831} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4831} |
| `desktopOtherPssKb` | {'int': 4831} |
| `egressTunnelPssKb` | {'int': 4831} |
| `execDaemonPrimaryPssKb` | {'int': 4831} |
| `execDaemonWindowProcesses` | {'int': 4831} |
| `execDaemonWindowPssKb` | {'int': 4831} |
| `exitWatchPssKb` | {'int': 4831} |
| `kind` | {'str': 4831} |
| `memoryTuning` | {'bool': 4831} |
| `memoryWatchPssKb` | {'int': 4831} |
| `picomPssKb` | {'int': 4831} |
| `playwrightServerPssKb` | {'int': 4831} |
| `playwrightWorkerPssKb` | {'int': 4831} |
| `sandHostPssKb` | {'int': 4831} |
| `sessionSyncPssKb` | {'int': 4831} |
| `storeFusePssKb` | {'int': 4831} |
| `supervisorPssKb` | {'int': 4831} |
| `systemdJournaldPssKb` | {'int': 4831} |
| `systemdOtherPssKb` | {'int': 4831} |
| `trustAnchorsPssKb` | {'int': 4831} |
| `uaGovernorPssKb` | {'int': 4831} |
| `unrecognizedNodeProcesses` | {'int': 4831} |
| `unrecognizedNodePssKb` | {'int': 4831} |
| `unrecognizedOtherPssKb` | {'int': 4831} |
| `webBotAuthPssKb` | {'int': 4831} |
| `websockifyPssKb` | {'int': 4831} |
| `windowRouterPssKb` | {'int': 4831} |
| `x11vncPssKb` | {'int': 4831} |
| `xfcePanelPssKb` | {'int': 4831} |
| `xfwm4PssKb` | {'int': 4831} |
| `xvfbPssKb` | {'int': 4831} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1027} |
| `kind` | {'str': 1027} |
| `source` | {'str': 1027} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4831 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
