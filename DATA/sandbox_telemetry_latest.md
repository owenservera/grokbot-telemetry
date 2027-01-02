# sandbox_telemetry_parse — 2027-01-02 04:39:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7225798 lines=10322
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4661 |
| `process_role_sample` | 4661 |
| `store_fuse_start` | 988 |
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
| `chromeBrowserPssKb` | {'int': 4661} |
| `chromeGpuPssKb` | {'int': 4661} |
| `chromeOtherPssKb` | {'int': 4661} |
| `chromeProcesses` | {'int': 4661} |
| `chromeProfiles` | {'int': 4661} |
| `chromeRendererMaxPssKb` | {'int': 4661} |
| `chromeRendererPssKb` | {'int': 4661} |
| `chromeRenderers` | {'int': 4661} |
| `chromeTabs` | {'int': 4661} |
| `chromeTabsProbedProfiles` | {'int': 4661} |
| `chromeUtilityPssKb` | {'int': 4661} |
| `desktopPssKb` | {'int': 4661} |
| `hostPssKb` | {'int': 4661} |
| `initMode` | {'str': 4661} |
| `kind` | {'str': 4661} |
| `memAvailableKb` | {'int': 4661} |
| `memTotalKb` | {'int': 4661} |
| `memoryTuning` | {'bool': 4661} |
| `otherPssKb` | {'int': 4661} |
| `processes` | {'int': 4661} |
| `pssFallbackProcesses` | {'int': 4661} |
| `pssShmemKb` | {'int': 4661} |
| `shmemKb` | {'int': 4661} |
| `systemdProcesses` | {'int': 4661} |
| `systemdPssKb` | {'int': 4661} |
| `tmpfsDevShmKb` | {'int': 4661} |
| `tmpfsOtherKb` | {'int': 4661} |
| `tmpfsRunKb` | {'int': 4661} |
| `tmpfsRunUserKb` | {'int': 4661} |
| `tmpfsTailnetKb` | {'int': 4661} |
| `tmpfsTotalUsedKb` | {'int': 4661} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4661} |
| `boundedLogPssKb` | {'int': 4661} |
| `boxNodeOtherPssKb` | {'int': 4661} |
| `boxSystemPssKb` | {'int': 4661} |
| `cookiePersistPssKb` | {'int': 4661} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4661} |
| `desktopOtherPssKb` | {'int': 4661} |
| `egressTunnelPssKb` | {'int': 4661} |
| `execDaemonPrimaryPssKb` | {'int': 4661} |
| `execDaemonWindowProcesses` | {'int': 4661} |
| `execDaemonWindowPssKb` | {'int': 4661} |
| `exitWatchPssKb` | {'int': 4661} |
| `kind` | {'str': 4661} |
| `memoryTuning` | {'bool': 4661} |
| `memoryWatchPssKb` | {'int': 4661} |
| `picomPssKb` | {'int': 4661} |
| `playwrightServerPssKb` | {'int': 4661} |
| `playwrightWorkerPssKb` | {'int': 4661} |
| `sandHostPssKb` | {'int': 4661} |
| `sessionSyncPssKb` | {'int': 4661} |
| `storeFusePssKb` | {'int': 4661} |
| `supervisorPssKb` | {'int': 4661} |
| `systemdJournaldPssKb` | {'int': 4661} |
| `systemdOtherPssKb` | {'int': 4661} |
| `trustAnchorsPssKb` | {'int': 4661} |
| `uaGovernorPssKb` | {'int': 4661} |
| `unrecognizedNodeProcesses` | {'int': 4661} |
| `unrecognizedNodePssKb` | {'int': 4661} |
| `unrecognizedOtherPssKb` | {'int': 4661} |
| `webBotAuthPssKb` | {'int': 4661} |
| `websockifyPssKb` | {'int': 4661} |
| `windowRouterPssKb` | {'int': 4661} |
| `x11vncPssKb` | {'int': 4661} |
| `xfcePanelPssKb` | {'int': 4661} |
| `xfwm4PssKb` | {'int': 4661} |
| `xvfbPssKb` | {'int': 4661} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4661 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
