# sandbox_telemetry_parse — 2027-01-02 12:15:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7726548 lines=11037
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4984 |
| `process_role_sample` | 4984 |
| `store_fuse_start` | 1057 |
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
| `chromeBrowserPssKb` | {'int': 4984} |
| `chromeGpuPssKb` | {'int': 4984} |
| `chromeOtherPssKb` | {'int': 4984} |
| `chromeProcesses` | {'int': 4984} |
| `chromeProfiles` | {'int': 4984} |
| `chromeRendererMaxPssKb` | {'int': 4984} |
| `chromeRendererPssKb` | {'int': 4984} |
| `chromeRenderers` | {'int': 4984} |
| `chromeTabs` | {'int': 4984} |
| `chromeTabsProbedProfiles` | {'int': 4984} |
| `chromeUtilityPssKb` | {'int': 4984} |
| `desktopPssKb` | {'int': 4984} |
| `hostPssKb` | {'int': 4984} |
| `initMode` | {'str': 4984} |
| `kind` | {'str': 4984} |
| `memAvailableKb` | {'int': 4984} |
| `memTotalKb` | {'int': 4984} |
| `memoryTuning` | {'bool': 4984} |
| `otherPssKb` | {'int': 4984} |
| `processes` | {'int': 4984} |
| `pssFallbackProcesses` | {'int': 4984} |
| `pssShmemKb` | {'int': 4984} |
| `shmemKb` | {'int': 4984} |
| `systemdProcesses` | {'int': 4984} |
| `systemdPssKb` | {'int': 4984} |
| `tmpfsDevShmKb` | {'int': 4984} |
| `tmpfsOtherKb` | {'int': 4984} |
| `tmpfsRunKb` | {'int': 4984} |
| `tmpfsRunUserKb` | {'int': 4984} |
| `tmpfsTailnetKb` | {'int': 4984} |
| `tmpfsTotalUsedKb` | {'int': 4984} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4984} |
| `boundedLogPssKb` | {'int': 4984} |
| `boxNodeOtherPssKb` | {'int': 4984} |
| `boxSystemPssKb` | {'int': 4984} |
| `cookiePersistPssKb` | {'int': 4984} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4984} |
| `desktopOtherPssKb` | {'int': 4984} |
| `egressTunnelPssKb` | {'int': 4984} |
| `execDaemonPrimaryPssKb` | {'int': 4984} |
| `execDaemonWindowProcesses` | {'int': 4984} |
| `execDaemonWindowPssKb` | {'int': 4984} |
| `exitWatchPssKb` | {'int': 4984} |
| `kind` | {'str': 4984} |
| `memoryTuning` | {'bool': 4984} |
| `memoryWatchPssKb` | {'int': 4984} |
| `picomPssKb` | {'int': 4984} |
| `playwrightServerPssKb` | {'int': 4984} |
| `playwrightWorkerPssKb` | {'int': 4984} |
| `sandHostPssKb` | {'int': 4984} |
| `sessionSyncPssKb` | {'int': 4984} |
| `storeFusePssKb` | {'int': 4984} |
| `supervisorPssKb` | {'int': 4984} |
| `systemdJournaldPssKb` | {'int': 4984} |
| `systemdOtherPssKb` | {'int': 4984} |
| `trustAnchorsPssKb` | {'int': 4984} |
| `uaGovernorPssKb` | {'int': 4984} |
| `unrecognizedNodeProcesses` | {'int': 4984} |
| `unrecognizedNodePssKb` | {'int': 4984} |
| `unrecognizedOtherPssKb` | {'int': 4984} |
| `webBotAuthPssKb` | {'int': 4984} |
| `websockifyPssKb` | {'int': 4984} |
| `windowRouterPssKb` | {'int': 4984} |
| `x11vncPssKb` | {'int': 4984} |
| `xfcePanelPssKb` | {'int': 4984} |
| `xfwm4PssKb` | {'int': 4984} |
| `xvfbPssKb` | {'int': 4984} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1057} |
| `kind` | {'str': 1057} |
| `source` | {'str': 1057} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4984 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
