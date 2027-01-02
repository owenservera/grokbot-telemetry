# sandbox_telemetry_parse — 2027-01-02 16:42:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8020977 lines=11454
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5174 |
| `process_role_sample` | 5174 |
| `store_fuse_start` | 1094 |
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
| `chromeBrowserPssKb` | {'int': 5174} |
| `chromeGpuPssKb` | {'int': 5174} |
| `chromeOtherPssKb` | {'int': 5174} |
| `chromeProcesses` | {'int': 5174} |
| `chromeProfiles` | {'int': 5174} |
| `chromeRendererMaxPssKb` | {'int': 5174} |
| `chromeRendererPssKb` | {'int': 5174} |
| `chromeRenderers` | {'int': 5174} |
| `chromeTabs` | {'int': 5174} |
| `chromeTabsProbedProfiles` | {'int': 5174} |
| `chromeUtilityPssKb` | {'int': 5174} |
| `desktopPssKb` | {'int': 5174} |
| `hostPssKb` | {'int': 5174} |
| `initMode` | {'str': 5174} |
| `kind` | {'str': 5174} |
| `memAvailableKb` | {'int': 5174} |
| `memTotalKb` | {'int': 5174} |
| `memoryTuning` | {'bool': 5174} |
| `otherPssKb` | {'int': 5174} |
| `processes` | {'int': 5174} |
| `pssFallbackProcesses` | {'int': 5174} |
| `pssShmemKb` | {'int': 5174} |
| `shmemKb` | {'int': 5174} |
| `systemdProcesses` | {'int': 5174} |
| `systemdPssKb` | {'int': 5174} |
| `tmpfsDevShmKb` | {'int': 5174} |
| `tmpfsOtherKb` | {'int': 5174} |
| `tmpfsRunKb` | {'int': 5174} |
| `tmpfsRunUserKb` | {'int': 5174} |
| `tmpfsTailnetKb` | {'int': 5174} |
| `tmpfsTotalUsedKb` | {'int': 5174} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5174} |
| `boundedLogPssKb` | {'int': 5174} |
| `boxNodeOtherPssKb` | {'int': 5174} |
| `boxSystemPssKb` | {'int': 5174} |
| `cookiePersistPssKb` | {'int': 5174} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5174} |
| `desktopOtherPssKb` | {'int': 5174} |
| `egressTunnelPssKb` | {'int': 5174} |
| `execDaemonPrimaryPssKb` | {'int': 5174} |
| `execDaemonWindowProcesses` | {'int': 5174} |
| `execDaemonWindowPssKb` | {'int': 5174} |
| `exitWatchPssKb` | {'int': 5174} |
| `kind` | {'str': 5174} |
| `memoryTuning` | {'bool': 5174} |
| `memoryWatchPssKb` | {'int': 5174} |
| `picomPssKb` | {'int': 5174} |
| `playwrightServerPssKb` | {'int': 5174} |
| `playwrightWorkerPssKb` | {'int': 5174} |
| `sandHostPssKb` | {'int': 5174} |
| `sessionSyncPssKb` | {'int': 5174} |
| `storeFusePssKb` | {'int': 5174} |
| `supervisorPssKb` | {'int': 5174} |
| `systemdJournaldPssKb` | {'int': 5174} |
| `systemdOtherPssKb` | {'int': 5174} |
| `trustAnchorsPssKb` | {'int': 5174} |
| `uaGovernorPssKb` | {'int': 5174} |
| `unrecognizedNodeProcesses` | {'int': 5174} |
| `unrecognizedNodePssKb` | {'int': 5174} |
| `unrecognizedOtherPssKb` | {'int': 5174} |
| `webBotAuthPssKb` | {'int': 5174} |
| `websockifyPssKb` | {'int': 5174} |
| `windowRouterPssKb` | {'int': 5174} |
| `x11vncPssKb` | {'int': 5174} |
| `xfcePanelPssKb` | {'int': 5174} |
| `xfwm4PssKb` | {'int': 5174} |
| `xvfbPssKb` | {'int': 5174} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5174 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
