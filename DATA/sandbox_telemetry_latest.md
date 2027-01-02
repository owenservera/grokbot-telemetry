# sandbox_telemetry_parse — 2027-01-02 04:13:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7191778 lines=10275
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4639 |
| `process_role_sample` | 4639 |
| `store_fuse_start` | 985 |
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
| `chromeBrowserPssKb` | {'int': 4639} |
| `chromeGpuPssKb` | {'int': 4639} |
| `chromeOtherPssKb` | {'int': 4639} |
| `chromeProcesses` | {'int': 4639} |
| `chromeProfiles` | {'int': 4639} |
| `chromeRendererMaxPssKb` | {'int': 4639} |
| `chromeRendererPssKb` | {'int': 4639} |
| `chromeRenderers` | {'int': 4639} |
| `chromeTabs` | {'int': 4639} |
| `chromeTabsProbedProfiles` | {'int': 4639} |
| `chromeUtilityPssKb` | {'int': 4639} |
| `desktopPssKb` | {'int': 4639} |
| `hostPssKb` | {'int': 4639} |
| `initMode` | {'str': 4639} |
| `kind` | {'str': 4639} |
| `memAvailableKb` | {'int': 4639} |
| `memTotalKb` | {'int': 4639} |
| `memoryTuning` | {'bool': 4639} |
| `otherPssKb` | {'int': 4639} |
| `processes` | {'int': 4639} |
| `pssFallbackProcesses` | {'int': 4639} |
| `pssShmemKb` | {'int': 4639} |
| `shmemKb` | {'int': 4639} |
| `systemdProcesses` | {'int': 4639} |
| `systemdPssKb` | {'int': 4639} |
| `tmpfsDevShmKb` | {'int': 4639} |
| `tmpfsOtherKb` | {'int': 4639} |
| `tmpfsRunKb` | {'int': 4639} |
| `tmpfsRunUserKb` | {'int': 4639} |
| `tmpfsTailnetKb` | {'int': 4639} |
| `tmpfsTotalUsedKb` | {'int': 4639} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4639} |
| `boundedLogPssKb` | {'int': 4639} |
| `boxNodeOtherPssKb` | {'int': 4639} |
| `boxSystemPssKb` | {'int': 4639} |
| `cookiePersistPssKb` | {'int': 4639} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4639} |
| `desktopOtherPssKb` | {'int': 4639} |
| `egressTunnelPssKb` | {'int': 4639} |
| `execDaemonPrimaryPssKb` | {'int': 4639} |
| `execDaemonWindowProcesses` | {'int': 4639} |
| `execDaemonWindowPssKb` | {'int': 4639} |
| `exitWatchPssKb` | {'int': 4639} |
| `kind` | {'str': 4639} |
| `memoryTuning` | {'bool': 4639} |
| `memoryWatchPssKb` | {'int': 4639} |
| `picomPssKb` | {'int': 4639} |
| `playwrightServerPssKb` | {'int': 4639} |
| `playwrightWorkerPssKb` | {'int': 4639} |
| `sandHostPssKb` | {'int': 4639} |
| `sessionSyncPssKb` | {'int': 4639} |
| `storeFusePssKb` | {'int': 4639} |
| `supervisorPssKb` | {'int': 4639} |
| `systemdJournaldPssKb` | {'int': 4639} |
| `systemdOtherPssKb` | {'int': 4639} |
| `trustAnchorsPssKb` | {'int': 4639} |
| `uaGovernorPssKb` | {'int': 4639} |
| `unrecognizedNodeProcesses` | {'int': 4639} |
| `unrecognizedNodePssKb` | {'int': 4639} |
| `unrecognizedOtherPssKb` | {'int': 4639} |
| `webBotAuthPssKb` | {'int': 4639} |
| `websockifyPssKb` | {'int': 4639} |
| `windowRouterPssKb` | {'int': 4639} |
| `x11vncPssKb` | {'int': 4639} |
| `xfcePanelPssKb` | {'int': 4639} |
| `xfwm4PssKb` | {'int': 4639} |
| `xvfbPssKb` | {'int': 4639} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 985} |
| `kind` | {'str': 985} |
| `source` | {'str': 985} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4639 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
