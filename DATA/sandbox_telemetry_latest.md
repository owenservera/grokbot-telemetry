# sandbox_telemetry_parse — 2027-01-02 17:41:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8090818 lines=11554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5219 |
| `process_role_sample` | 5219 |
| `store_fuse_start` | 1102 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5219} |
| `chromeGpuPssKb` | {'int': 5219} |
| `chromeOtherPssKb` | {'int': 5219} |
| `chromeProcesses` | {'int': 5219} |
| `chromeProfiles` | {'int': 5219} |
| `chromeRendererMaxPssKb` | {'int': 5219} |
| `chromeRendererPssKb` | {'int': 5219} |
| `chromeRenderers` | {'int': 5219} |
| `chromeTabs` | {'int': 5219} |
| `chromeTabsProbedProfiles` | {'int': 5219} |
| `chromeUtilityPssKb` | {'int': 5219} |
| `desktopPssKb` | {'int': 5219} |
| `hostPssKb` | {'int': 5219} |
| `initMode` | {'str': 5219} |
| `kind` | {'str': 5219} |
| `memAvailableKb` | {'int': 5219} |
| `memTotalKb` | {'int': 5219} |
| `memoryTuning` | {'bool': 5219} |
| `otherPssKb` | {'int': 5219} |
| `processes` | {'int': 5219} |
| `pssFallbackProcesses` | {'int': 5219} |
| `pssShmemKb` | {'int': 5219} |
| `shmemKb` | {'int': 5219} |
| `systemdProcesses` | {'int': 5219} |
| `systemdPssKb` | {'int': 5219} |
| `tmpfsDevShmKb` | {'int': 5219} |
| `tmpfsOtherKb` | {'int': 5219} |
| `tmpfsRunKb` | {'int': 5219} |
| `tmpfsRunUserKb` | {'int': 5219} |
| `tmpfsTailnetKb` | {'int': 5219} |
| `tmpfsTotalUsedKb` | {'int': 5219} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5219} |
| `boundedLogPssKb` | {'int': 5219} |
| `boxNodeOtherPssKb` | {'int': 5219} |
| `boxSystemPssKb` | {'int': 5219} |
| `cookiePersistPssKb` | {'int': 5219} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5219} |
| `desktopOtherPssKb` | {'int': 5219} |
| `egressTunnelPssKb` | {'int': 5219} |
| `execDaemonPrimaryPssKb` | {'int': 5219} |
| `execDaemonWindowProcesses` | {'int': 5219} |
| `execDaemonWindowPssKb` | {'int': 5219} |
| `exitWatchPssKb` | {'int': 5219} |
| `kind` | {'str': 5219} |
| `memoryTuning` | {'bool': 5219} |
| `memoryWatchPssKb` | {'int': 5219} |
| `picomPssKb` | {'int': 5219} |
| `playwrightServerPssKb` | {'int': 5219} |
| `playwrightWorkerPssKb` | {'int': 5219} |
| `sandHostPssKb` | {'int': 5219} |
| `sessionSyncPssKb` | {'int': 5219} |
| `storeFusePssKb` | {'int': 5219} |
| `supervisorPssKb` | {'int': 5219} |
| `systemdJournaldPssKb` | {'int': 5219} |
| `systemdOtherPssKb` | {'int': 5219} |
| `trustAnchorsPssKb` | {'int': 5219} |
| `uaGovernorPssKb` | {'int': 5219} |
| `unrecognizedNodeProcesses` | {'int': 5219} |
| `unrecognizedNodePssKb` | {'int': 5219} |
| `unrecognizedOtherPssKb` | {'int': 5219} |
| `webBotAuthPssKb` | {'int': 5219} |
| `websockifyPssKb` | {'int': 5219} |
| `windowRouterPssKb` | {'int': 5219} |
| `x11vncPssKb` | {'int': 5219} |
| `xfcePanelPssKb` | {'int': 5219} |
| `xfwm4PssKb` | {'int': 5219} |
| `xvfbPssKb` | {'int': 5219} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1102} |
| `kind` | {'str': 1102} |
| `source` | {'str': 1102} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5219 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
