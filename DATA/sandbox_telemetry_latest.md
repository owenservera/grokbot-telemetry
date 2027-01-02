# sandbox_telemetry_parse — 2027-01-02 01:46:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7030742 lines=10047
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4535 |
| `process_role_sample` | 4535 |
| `store_fuse_start` | 965 |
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
| `chromeBrowserPssKb` | {'int': 4535} |
| `chromeGpuPssKb` | {'int': 4535} |
| `chromeOtherPssKb` | {'int': 4535} |
| `chromeProcesses` | {'int': 4535} |
| `chromeProfiles` | {'int': 4535} |
| `chromeRendererMaxPssKb` | {'int': 4535} |
| `chromeRendererPssKb` | {'int': 4535} |
| `chromeRenderers` | {'int': 4535} |
| `chromeTabs` | {'int': 4535} |
| `chromeTabsProbedProfiles` | {'int': 4535} |
| `chromeUtilityPssKb` | {'int': 4535} |
| `desktopPssKb` | {'int': 4535} |
| `hostPssKb` | {'int': 4535} |
| `initMode` | {'str': 4535} |
| `kind` | {'str': 4535} |
| `memAvailableKb` | {'int': 4535} |
| `memTotalKb` | {'int': 4535} |
| `memoryTuning` | {'bool': 4535} |
| `otherPssKb` | {'int': 4535} |
| `processes` | {'int': 4535} |
| `pssFallbackProcesses` | {'int': 4535} |
| `pssShmemKb` | {'int': 4535} |
| `shmemKb` | {'int': 4535} |
| `systemdProcesses` | {'int': 4535} |
| `systemdPssKb` | {'int': 4535} |
| `tmpfsDevShmKb` | {'int': 4535} |
| `tmpfsOtherKb` | {'int': 4535} |
| `tmpfsRunKb` | {'int': 4535} |
| `tmpfsRunUserKb` | {'int': 4535} |
| `tmpfsTailnetKb` | {'int': 4535} |
| `tmpfsTotalUsedKb` | {'int': 4535} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4535} |
| `boundedLogPssKb` | {'int': 4535} |
| `boxNodeOtherPssKb` | {'int': 4535} |
| `boxSystemPssKb` | {'int': 4535} |
| `cookiePersistPssKb` | {'int': 4535} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4535} |
| `desktopOtherPssKb` | {'int': 4535} |
| `egressTunnelPssKb` | {'int': 4535} |
| `execDaemonPrimaryPssKb` | {'int': 4535} |
| `execDaemonWindowProcesses` | {'int': 4535} |
| `execDaemonWindowPssKb` | {'int': 4535} |
| `exitWatchPssKb` | {'int': 4535} |
| `kind` | {'str': 4535} |
| `memoryTuning` | {'bool': 4535} |
| `memoryWatchPssKb` | {'int': 4535} |
| `picomPssKb` | {'int': 4535} |
| `playwrightServerPssKb` | {'int': 4535} |
| `playwrightWorkerPssKb` | {'int': 4535} |
| `sandHostPssKb` | {'int': 4535} |
| `sessionSyncPssKb` | {'int': 4535} |
| `storeFusePssKb` | {'int': 4535} |
| `supervisorPssKb` | {'int': 4535} |
| `systemdJournaldPssKb` | {'int': 4535} |
| `systemdOtherPssKb` | {'int': 4535} |
| `trustAnchorsPssKb` | {'int': 4535} |
| `uaGovernorPssKb` | {'int': 4535} |
| `unrecognizedNodeProcesses` | {'int': 4535} |
| `unrecognizedNodePssKb` | {'int': 4535} |
| `unrecognizedOtherPssKb` | {'int': 4535} |
| `webBotAuthPssKb` | {'int': 4535} |
| `websockifyPssKb` | {'int': 4535} |
| `windowRouterPssKb` | {'int': 4535} |
| `x11vncPssKb` | {'int': 4535} |
| `xfcePanelPssKb` | {'int': 4535} |
| `xfwm4PssKb` | {'int': 4535} |
| `xvfbPssKb` | {'int': 4535} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4535 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
