# sandbox_telemetry_parse — 2027-01-02 11:18:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7664504 lines=10948
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4944 |
| `process_role_sample` | 4944 |
| `store_fuse_start` | 1048 |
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
| `chromeBrowserPssKb` | {'int': 4944} |
| `chromeGpuPssKb` | {'int': 4944} |
| `chromeOtherPssKb` | {'int': 4944} |
| `chromeProcesses` | {'int': 4944} |
| `chromeProfiles` | {'int': 4944} |
| `chromeRendererMaxPssKb` | {'int': 4944} |
| `chromeRendererPssKb` | {'int': 4944} |
| `chromeRenderers` | {'int': 4944} |
| `chromeTabs` | {'int': 4944} |
| `chromeTabsProbedProfiles` | {'int': 4944} |
| `chromeUtilityPssKb` | {'int': 4944} |
| `desktopPssKb` | {'int': 4944} |
| `hostPssKb` | {'int': 4944} |
| `initMode` | {'str': 4944} |
| `kind` | {'str': 4944} |
| `memAvailableKb` | {'int': 4944} |
| `memTotalKb` | {'int': 4944} |
| `memoryTuning` | {'bool': 4944} |
| `otherPssKb` | {'int': 4944} |
| `processes` | {'int': 4944} |
| `pssFallbackProcesses` | {'int': 4944} |
| `pssShmemKb` | {'int': 4944} |
| `shmemKb` | {'int': 4944} |
| `systemdProcesses` | {'int': 4944} |
| `systemdPssKb` | {'int': 4944} |
| `tmpfsDevShmKb` | {'int': 4944} |
| `tmpfsOtherKb` | {'int': 4944} |
| `tmpfsRunKb` | {'int': 4944} |
| `tmpfsRunUserKb` | {'int': 4944} |
| `tmpfsTailnetKb` | {'int': 4944} |
| `tmpfsTotalUsedKb` | {'int': 4944} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4944} |
| `boundedLogPssKb` | {'int': 4944} |
| `boxNodeOtherPssKb` | {'int': 4944} |
| `boxSystemPssKb` | {'int': 4944} |
| `cookiePersistPssKb` | {'int': 4944} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4944} |
| `desktopOtherPssKb` | {'int': 4944} |
| `egressTunnelPssKb` | {'int': 4944} |
| `execDaemonPrimaryPssKb` | {'int': 4944} |
| `execDaemonWindowProcesses` | {'int': 4944} |
| `execDaemonWindowPssKb` | {'int': 4944} |
| `exitWatchPssKb` | {'int': 4944} |
| `kind` | {'str': 4944} |
| `memoryTuning` | {'bool': 4944} |
| `memoryWatchPssKb` | {'int': 4944} |
| `picomPssKb` | {'int': 4944} |
| `playwrightServerPssKb` | {'int': 4944} |
| `playwrightWorkerPssKb` | {'int': 4944} |
| `sandHostPssKb` | {'int': 4944} |
| `sessionSyncPssKb` | {'int': 4944} |
| `storeFusePssKb` | {'int': 4944} |
| `supervisorPssKb` | {'int': 4944} |
| `systemdJournaldPssKb` | {'int': 4944} |
| `systemdOtherPssKb` | {'int': 4944} |
| `trustAnchorsPssKb` | {'int': 4944} |
| `uaGovernorPssKb` | {'int': 4944} |
| `unrecognizedNodeProcesses` | {'int': 4944} |
| `unrecognizedNodePssKb` | {'int': 4944} |
| `unrecognizedOtherPssKb` | {'int': 4944} |
| `webBotAuthPssKb` | {'int': 4944} |
| `websockifyPssKb` | {'int': 4944} |
| `windowRouterPssKb` | {'int': 4944} |
| `x11vncPssKb` | {'int': 4944} |
| `xfcePanelPssKb` | {'int': 4944} |
| `xfwm4PssKb` | {'int': 4944} |
| `xvfbPssKb` | {'int': 4944} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1048} |
| `kind` | {'str': 1048} |
| `source` | {'str': 1048} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4944 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
