# sandbox_telemetry_parse — 2027-01-02 14:47:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7880470 lines=11261
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5083 |
| `process_role_sample` | 5083 |
| `store_fuse_start` | 1083 |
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
| `chromeBrowserPssKb` | {'int': 5083} |
| `chromeGpuPssKb` | {'int': 5083} |
| `chromeOtherPssKb` | {'int': 5083} |
| `chromeProcesses` | {'int': 5083} |
| `chromeProfiles` | {'int': 5083} |
| `chromeRendererMaxPssKb` | {'int': 5083} |
| `chromeRendererPssKb` | {'int': 5083} |
| `chromeRenderers` | {'int': 5083} |
| `chromeTabs` | {'int': 5083} |
| `chromeTabsProbedProfiles` | {'int': 5083} |
| `chromeUtilityPssKb` | {'int': 5083} |
| `desktopPssKb` | {'int': 5083} |
| `hostPssKb` | {'int': 5083} |
| `initMode` | {'str': 5083} |
| `kind` | {'str': 5083} |
| `memAvailableKb` | {'int': 5083} |
| `memTotalKb` | {'int': 5083} |
| `memoryTuning` | {'bool': 5083} |
| `otherPssKb` | {'int': 5083} |
| `processes` | {'int': 5083} |
| `pssFallbackProcesses` | {'int': 5083} |
| `pssShmemKb` | {'int': 5083} |
| `shmemKb` | {'int': 5083} |
| `systemdProcesses` | {'int': 5083} |
| `systemdPssKb` | {'int': 5083} |
| `tmpfsDevShmKb` | {'int': 5083} |
| `tmpfsOtherKb` | {'int': 5083} |
| `tmpfsRunKb` | {'int': 5083} |
| `tmpfsRunUserKb` | {'int': 5083} |
| `tmpfsTailnetKb` | {'int': 5083} |
| `tmpfsTotalUsedKb` | {'int': 5083} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5083} |
| `boundedLogPssKb` | {'int': 5083} |
| `boxNodeOtherPssKb` | {'int': 5083} |
| `boxSystemPssKb` | {'int': 5083} |
| `cookiePersistPssKb` | {'int': 5083} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5083} |
| `desktopOtherPssKb` | {'int': 5083} |
| `egressTunnelPssKb` | {'int': 5083} |
| `execDaemonPrimaryPssKb` | {'int': 5083} |
| `execDaemonWindowProcesses` | {'int': 5083} |
| `execDaemonWindowPssKb` | {'int': 5083} |
| `exitWatchPssKb` | {'int': 5083} |
| `kind` | {'str': 5083} |
| `memoryTuning` | {'bool': 5083} |
| `memoryWatchPssKb` | {'int': 5083} |
| `picomPssKb` | {'int': 5083} |
| `playwrightServerPssKb` | {'int': 5083} |
| `playwrightWorkerPssKb` | {'int': 5083} |
| `sandHostPssKb` | {'int': 5083} |
| `sessionSyncPssKb` | {'int': 5083} |
| `storeFusePssKb` | {'int': 5083} |
| `supervisorPssKb` | {'int': 5083} |
| `systemdJournaldPssKb` | {'int': 5083} |
| `systemdOtherPssKb` | {'int': 5083} |
| `trustAnchorsPssKb` | {'int': 5083} |
| `uaGovernorPssKb` | {'int': 5083} |
| `unrecognizedNodeProcesses` | {'int': 5083} |
| `unrecognizedNodePssKb` | {'int': 5083} |
| `unrecognizedOtherPssKb` | {'int': 5083} |
| `webBotAuthPssKb` | {'int': 5083} |
| `websockifyPssKb` | {'int': 5083} |
| `windowRouterPssKb` | {'int': 5083} |
| `x11vncPssKb` | {'int': 5083} |
| `xfcePanelPssKb` | {'int': 5083} |
| `xfwm4PssKb` | {'int': 5083} |
| `xvfbPssKb` | {'int': 5083} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1083} |
| `kind` | {'str': 1083} |
| `source` | {'str': 1083} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5083 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
