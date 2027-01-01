# sandbox_telemetry_parse — 2027-01-01 16:36:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6458184 lines=9223
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4166 |
| `process_role_sample` | 4166 |
| `store_fuse_start` | 879 |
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
| `chromeBrowserPssKb` | {'int': 4166} |
| `chromeGpuPssKb` | {'int': 4166} |
| `chromeOtherPssKb` | {'int': 4166} |
| `chromeProcesses` | {'int': 4166} |
| `chromeProfiles` | {'int': 4166} |
| `chromeRendererMaxPssKb` | {'int': 4166} |
| `chromeRendererPssKb` | {'int': 4166} |
| `chromeRenderers` | {'int': 4166} |
| `chromeTabs` | {'int': 4166} |
| `chromeTabsProbedProfiles` | {'int': 4166} |
| `chromeUtilityPssKb` | {'int': 4166} |
| `desktopPssKb` | {'int': 4166} |
| `hostPssKb` | {'int': 4166} |
| `initMode` | {'str': 4166} |
| `kind` | {'str': 4166} |
| `memAvailableKb` | {'int': 4166} |
| `memTotalKb` | {'int': 4166} |
| `memoryTuning` | {'bool': 4166} |
| `otherPssKb` | {'int': 4166} |
| `processes` | {'int': 4166} |
| `pssFallbackProcesses` | {'int': 4166} |
| `pssShmemKb` | {'int': 4166} |
| `shmemKb` | {'int': 4166} |
| `systemdProcesses` | {'int': 4166} |
| `systemdPssKb` | {'int': 4166} |
| `tmpfsDevShmKb` | {'int': 4166} |
| `tmpfsOtherKb` | {'int': 4166} |
| `tmpfsRunKb` | {'int': 4166} |
| `tmpfsRunUserKb` | {'int': 4166} |
| `tmpfsTailnetKb` | {'int': 4166} |
| `tmpfsTotalUsedKb` | {'int': 4166} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4166} |
| `boundedLogPssKb` | {'int': 4166} |
| `boxNodeOtherPssKb` | {'int': 4166} |
| `boxSystemPssKb` | {'int': 4166} |
| `cookiePersistPssKb` | {'int': 4166} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4166} |
| `desktopOtherPssKb` | {'int': 4166} |
| `egressTunnelPssKb` | {'int': 4166} |
| `execDaemonPrimaryPssKb` | {'int': 4166} |
| `execDaemonWindowProcesses` | {'int': 4166} |
| `execDaemonWindowPssKb` | {'int': 4166} |
| `exitWatchPssKb` | {'int': 4166} |
| `kind` | {'str': 4166} |
| `memoryTuning` | {'bool': 4166} |
| `memoryWatchPssKb` | {'int': 4166} |
| `picomPssKb` | {'int': 4166} |
| `playwrightServerPssKb` | {'int': 4166} |
| `playwrightWorkerPssKb` | {'int': 4166} |
| `sandHostPssKb` | {'int': 4166} |
| `sessionSyncPssKb` | {'int': 4166} |
| `storeFusePssKb` | {'int': 4166} |
| `supervisorPssKb` | {'int': 4166} |
| `systemdJournaldPssKb` | {'int': 4166} |
| `systemdOtherPssKb` | {'int': 4166} |
| `trustAnchorsPssKb` | {'int': 4166} |
| `uaGovernorPssKb` | {'int': 4166} |
| `unrecognizedNodeProcesses` | {'int': 4166} |
| `unrecognizedNodePssKb` | {'int': 4166} |
| `unrecognizedOtherPssKb` | {'int': 4166} |
| `webBotAuthPssKb` | {'int': 4166} |
| `websockifyPssKb` | {'int': 4166} |
| `windowRouterPssKb` | {'int': 4166} |
| `x11vncPssKb` | {'int': 4166} |
| `xfcePanelPssKb` | {'int': 4166} |
| `xfwm4PssKb` | {'int': 4166} |
| `xvfbPssKb` | {'int': 4166} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 879} |
| `kind` | {'str': 879} |
| `source` | {'str': 879} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4166 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
