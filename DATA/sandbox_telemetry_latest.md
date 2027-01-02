# sandbox_telemetry_parse — 2027-01-02 03:58:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7173224 lines=10249
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4627 |
| `process_role_sample` | 4627 |
| `store_fuse_start` | 983 |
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
| `chromeBrowserPssKb` | {'int': 4627} |
| `chromeGpuPssKb` | {'int': 4627} |
| `chromeOtherPssKb` | {'int': 4627} |
| `chromeProcesses` | {'int': 4627} |
| `chromeProfiles` | {'int': 4627} |
| `chromeRendererMaxPssKb` | {'int': 4627} |
| `chromeRendererPssKb` | {'int': 4627} |
| `chromeRenderers` | {'int': 4627} |
| `chromeTabs` | {'int': 4627} |
| `chromeTabsProbedProfiles` | {'int': 4627} |
| `chromeUtilityPssKb` | {'int': 4627} |
| `desktopPssKb` | {'int': 4627} |
| `hostPssKb` | {'int': 4627} |
| `initMode` | {'str': 4627} |
| `kind` | {'str': 4627} |
| `memAvailableKb` | {'int': 4627} |
| `memTotalKb` | {'int': 4627} |
| `memoryTuning` | {'bool': 4627} |
| `otherPssKb` | {'int': 4627} |
| `processes` | {'int': 4627} |
| `pssFallbackProcesses` | {'int': 4627} |
| `pssShmemKb` | {'int': 4627} |
| `shmemKb` | {'int': 4627} |
| `systemdProcesses` | {'int': 4627} |
| `systemdPssKb` | {'int': 4627} |
| `tmpfsDevShmKb` | {'int': 4627} |
| `tmpfsOtherKb` | {'int': 4627} |
| `tmpfsRunKb` | {'int': 4627} |
| `tmpfsRunUserKb` | {'int': 4627} |
| `tmpfsTailnetKb` | {'int': 4627} |
| `tmpfsTotalUsedKb` | {'int': 4627} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4627} |
| `boundedLogPssKb` | {'int': 4627} |
| `boxNodeOtherPssKb` | {'int': 4627} |
| `boxSystemPssKb` | {'int': 4627} |
| `cookiePersistPssKb` | {'int': 4627} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4627} |
| `desktopOtherPssKb` | {'int': 4627} |
| `egressTunnelPssKb` | {'int': 4627} |
| `execDaemonPrimaryPssKb` | {'int': 4627} |
| `execDaemonWindowProcesses` | {'int': 4627} |
| `execDaemonWindowPssKb` | {'int': 4627} |
| `exitWatchPssKb` | {'int': 4627} |
| `kind` | {'str': 4627} |
| `memoryTuning` | {'bool': 4627} |
| `memoryWatchPssKb` | {'int': 4627} |
| `picomPssKb` | {'int': 4627} |
| `playwrightServerPssKb` | {'int': 4627} |
| `playwrightWorkerPssKb` | {'int': 4627} |
| `sandHostPssKb` | {'int': 4627} |
| `sessionSyncPssKb` | {'int': 4627} |
| `storeFusePssKb` | {'int': 4627} |
| `supervisorPssKb` | {'int': 4627} |
| `systemdJournaldPssKb` | {'int': 4627} |
| `systemdOtherPssKb` | {'int': 4627} |
| `trustAnchorsPssKb` | {'int': 4627} |
| `uaGovernorPssKb` | {'int': 4627} |
| `unrecognizedNodeProcesses` | {'int': 4627} |
| `unrecognizedNodePssKb` | {'int': 4627} |
| `unrecognizedOtherPssKb` | {'int': 4627} |
| `webBotAuthPssKb` | {'int': 4627} |
| `websockifyPssKb` | {'int': 4627} |
| `windowRouterPssKb` | {'int': 4627} |
| `x11vncPssKb` | {'int': 4627} |
| `xfcePanelPssKb` | {'int': 4627} |
| `xfwm4PssKb` | {'int': 4627} |
| `xvfbPssKb` | {'int': 4627} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 983} |
| `kind` | {'str': 983} |
| `source` | {'str': 983} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4627 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
