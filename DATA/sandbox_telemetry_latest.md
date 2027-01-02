# sandbox_telemetry_parse — 2027-01-02 04:27:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7207354 lines=10298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4649 |
| `process_role_sample` | 4649 |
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
| `chromeBrowserPssKb` | {'int': 4649} |
| `chromeGpuPssKb` | {'int': 4649} |
| `chromeOtherPssKb` | {'int': 4649} |
| `chromeProcesses` | {'int': 4649} |
| `chromeProfiles` | {'int': 4649} |
| `chromeRendererMaxPssKb` | {'int': 4649} |
| `chromeRendererPssKb` | {'int': 4649} |
| `chromeRenderers` | {'int': 4649} |
| `chromeTabs` | {'int': 4649} |
| `chromeTabsProbedProfiles` | {'int': 4649} |
| `chromeUtilityPssKb` | {'int': 4649} |
| `desktopPssKb` | {'int': 4649} |
| `hostPssKb` | {'int': 4649} |
| `initMode` | {'str': 4649} |
| `kind` | {'str': 4649} |
| `memAvailableKb` | {'int': 4649} |
| `memTotalKb` | {'int': 4649} |
| `memoryTuning` | {'bool': 4649} |
| `otherPssKb` | {'int': 4649} |
| `processes` | {'int': 4649} |
| `pssFallbackProcesses` | {'int': 4649} |
| `pssShmemKb` | {'int': 4649} |
| `shmemKb` | {'int': 4649} |
| `systemdProcesses` | {'int': 4649} |
| `systemdPssKb` | {'int': 4649} |
| `tmpfsDevShmKb` | {'int': 4649} |
| `tmpfsOtherKb` | {'int': 4649} |
| `tmpfsRunKb` | {'int': 4649} |
| `tmpfsRunUserKb` | {'int': 4649} |
| `tmpfsTailnetKb` | {'int': 4649} |
| `tmpfsTotalUsedKb` | {'int': 4649} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4649} |
| `boundedLogPssKb` | {'int': 4649} |
| `boxNodeOtherPssKb` | {'int': 4649} |
| `boxSystemPssKb` | {'int': 4649} |
| `cookiePersistPssKb` | {'int': 4649} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4649} |
| `desktopOtherPssKb` | {'int': 4649} |
| `egressTunnelPssKb` | {'int': 4649} |
| `execDaemonPrimaryPssKb` | {'int': 4649} |
| `execDaemonWindowProcesses` | {'int': 4649} |
| `execDaemonWindowPssKb` | {'int': 4649} |
| `exitWatchPssKb` | {'int': 4649} |
| `kind` | {'str': 4649} |
| `memoryTuning` | {'bool': 4649} |
| `memoryWatchPssKb` | {'int': 4649} |
| `picomPssKb` | {'int': 4649} |
| `playwrightServerPssKb` | {'int': 4649} |
| `playwrightWorkerPssKb` | {'int': 4649} |
| `sandHostPssKb` | {'int': 4649} |
| `sessionSyncPssKb` | {'int': 4649} |
| `storeFusePssKb` | {'int': 4649} |
| `supervisorPssKb` | {'int': 4649} |
| `systemdJournaldPssKb` | {'int': 4649} |
| `systemdOtherPssKb` | {'int': 4649} |
| `trustAnchorsPssKb` | {'int': 4649} |
| `uaGovernorPssKb` | {'int': 4649} |
| `unrecognizedNodeProcesses` | {'int': 4649} |
| `unrecognizedNodePssKb` | {'int': 4649} |
| `unrecognizedOtherPssKb` | {'int': 4649} |
| `webBotAuthPssKb` | {'int': 4649} |
| `websockifyPssKb` | {'int': 4649} |
| `windowRouterPssKb` | {'int': 4649} |
| `x11vncPssKb` | {'int': 4649} |
| `xfcePanelPssKb` | {'int': 4649} |
| `xfwm4PssKb` | {'int': 4649} |
| `xvfbPssKb` | {'int': 4649} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4649 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
