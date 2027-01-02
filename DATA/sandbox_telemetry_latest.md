# sandbox_telemetry_parse — 2027-01-02 06:49:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7368697 lines=10529
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4753 |
| `process_role_sample` | 4753 |
| `store_fuse_start` | 1011 |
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
| `chromeBrowserPssKb` | {'int': 4753} |
| `chromeGpuPssKb` | {'int': 4753} |
| `chromeOtherPssKb` | {'int': 4753} |
| `chromeProcesses` | {'int': 4753} |
| `chromeProfiles` | {'int': 4753} |
| `chromeRendererMaxPssKb` | {'int': 4753} |
| `chromeRendererPssKb` | {'int': 4753} |
| `chromeRenderers` | {'int': 4753} |
| `chromeTabs` | {'int': 4753} |
| `chromeTabsProbedProfiles` | {'int': 4753} |
| `chromeUtilityPssKb` | {'int': 4753} |
| `desktopPssKb` | {'int': 4753} |
| `hostPssKb` | {'int': 4753} |
| `initMode` | {'str': 4753} |
| `kind` | {'str': 4753} |
| `memAvailableKb` | {'int': 4753} |
| `memTotalKb` | {'int': 4753} |
| `memoryTuning` | {'bool': 4753} |
| `otherPssKb` | {'int': 4753} |
| `processes` | {'int': 4753} |
| `pssFallbackProcesses` | {'int': 4753} |
| `pssShmemKb` | {'int': 4753} |
| `shmemKb` | {'int': 4753} |
| `systemdProcesses` | {'int': 4753} |
| `systemdPssKb` | {'int': 4753} |
| `tmpfsDevShmKb` | {'int': 4753} |
| `tmpfsOtherKb` | {'int': 4753} |
| `tmpfsRunKb` | {'int': 4753} |
| `tmpfsRunUserKb` | {'int': 4753} |
| `tmpfsTailnetKb` | {'int': 4753} |
| `tmpfsTotalUsedKb` | {'int': 4753} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4753} |
| `boundedLogPssKb` | {'int': 4753} |
| `boxNodeOtherPssKb` | {'int': 4753} |
| `boxSystemPssKb` | {'int': 4753} |
| `cookiePersistPssKb` | {'int': 4753} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4753} |
| `desktopOtherPssKb` | {'int': 4753} |
| `egressTunnelPssKb` | {'int': 4753} |
| `execDaemonPrimaryPssKb` | {'int': 4753} |
| `execDaemonWindowProcesses` | {'int': 4753} |
| `execDaemonWindowPssKb` | {'int': 4753} |
| `exitWatchPssKb` | {'int': 4753} |
| `kind` | {'str': 4753} |
| `memoryTuning` | {'bool': 4753} |
| `memoryWatchPssKb` | {'int': 4753} |
| `picomPssKb` | {'int': 4753} |
| `playwrightServerPssKb` | {'int': 4753} |
| `playwrightWorkerPssKb` | {'int': 4753} |
| `sandHostPssKb` | {'int': 4753} |
| `sessionSyncPssKb` | {'int': 4753} |
| `storeFusePssKb` | {'int': 4753} |
| `supervisorPssKb` | {'int': 4753} |
| `systemdJournaldPssKb` | {'int': 4753} |
| `systemdOtherPssKb` | {'int': 4753} |
| `trustAnchorsPssKb` | {'int': 4753} |
| `uaGovernorPssKb` | {'int': 4753} |
| `unrecognizedNodeProcesses` | {'int': 4753} |
| `unrecognizedNodePssKb` | {'int': 4753} |
| `unrecognizedOtherPssKb` | {'int': 4753} |
| `webBotAuthPssKb` | {'int': 4753} |
| `websockifyPssKb` | {'int': 4753} |
| `windowRouterPssKb` | {'int': 4753} |
| `x11vncPssKb` | {'int': 4753} |
| `xfcePanelPssKb` | {'int': 4753} |
| `xfwm4PssKb` | {'int': 4753} |
| `xvfbPssKb` | {'int': 4753} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1011} |
| `kind` | {'str': 1011} |
| `source` | {'str': 1011} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4753 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
