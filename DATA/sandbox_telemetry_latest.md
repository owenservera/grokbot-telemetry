# sandbox_telemetry_parse — 2027-01-02 14:35:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7867967 lines=11242
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5075 |
| `process_role_sample` | 5075 |
| `store_fuse_start` | 1080 |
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
| `chromeBrowserPssKb` | {'int': 5075} |
| `chromeGpuPssKb` | {'int': 5075} |
| `chromeOtherPssKb` | {'int': 5075} |
| `chromeProcesses` | {'int': 5075} |
| `chromeProfiles` | {'int': 5075} |
| `chromeRendererMaxPssKb` | {'int': 5075} |
| `chromeRendererPssKb` | {'int': 5075} |
| `chromeRenderers` | {'int': 5075} |
| `chromeTabs` | {'int': 5075} |
| `chromeTabsProbedProfiles` | {'int': 5075} |
| `chromeUtilityPssKb` | {'int': 5075} |
| `desktopPssKb` | {'int': 5075} |
| `hostPssKb` | {'int': 5075} |
| `initMode` | {'str': 5075} |
| `kind` | {'str': 5075} |
| `memAvailableKb` | {'int': 5075} |
| `memTotalKb` | {'int': 5075} |
| `memoryTuning` | {'bool': 5075} |
| `otherPssKb` | {'int': 5075} |
| `processes` | {'int': 5075} |
| `pssFallbackProcesses` | {'int': 5075} |
| `pssShmemKb` | {'int': 5075} |
| `shmemKb` | {'int': 5075} |
| `systemdProcesses` | {'int': 5075} |
| `systemdPssKb` | {'int': 5075} |
| `tmpfsDevShmKb` | {'int': 5075} |
| `tmpfsOtherKb` | {'int': 5075} |
| `tmpfsRunKb` | {'int': 5075} |
| `tmpfsRunUserKb` | {'int': 5075} |
| `tmpfsTailnetKb` | {'int': 5075} |
| `tmpfsTotalUsedKb` | {'int': 5075} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5075} |
| `boundedLogPssKb` | {'int': 5075} |
| `boxNodeOtherPssKb` | {'int': 5075} |
| `boxSystemPssKb` | {'int': 5075} |
| `cookiePersistPssKb` | {'int': 5075} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5075} |
| `desktopOtherPssKb` | {'int': 5075} |
| `egressTunnelPssKb` | {'int': 5075} |
| `execDaemonPrimaryPssKb` | {'int': 5075} |
| `execDaemonWindowProcesses` | {'int': 5075} |
| `execDaemonWindowPssKb` | {'int': 5075} |
| `exitWatchPssKb` | {'int': 5075} |
| `kind` | {'str': 5075} |
| `memoryTuning` | {'bool': 5075} |
| `memoryWatchPssKb` | {'int': 5075} |
| `picomPssKb` | {'int': 5075} |
| `playwrightServerPssKb` | {'int': 5075} |
| `playwrightWorkerPssKb` | {'int': 5075} |
| `sandHostPssKb` | {'int': 5075} |
| `sessionSyncPssKb` | {'int': 5075} |
| `storeFusePssKb` | {'int': 5075} |
| `supervisorPssKb` | {'int': 5075} |
| `systemdJournaldPssKb` | {'int': 5075} |
| `systemdOtherPssKb` | {'int': 5075} |
| `trustAnchorsPssKb` | {'int': 5075} |
| `uaGovernorPssKb` | {'int': 5075} |
| `unrecognizedNodeProcesses` | {'int': 5075} |
| `unrecognizedNodePssKb` | {'int': 5075} |
| `unrecognizedOtherPssKb` | {'int': 5075} |
| `webBotAuthPssKb` | {'int': 5075} |
| `websockifyPssKb` | {'int': 5075} |
| `windowRouterPssKb` | {'int': 5075} |
| `x11vncPssKb` | {'int': 5075} |
| `xfcePanelPssKb` | {'int': 5075} |
| `xfwm4PssKb` | {'int': 5075} |
| `xvfbPssKb` | {'int': 5075} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1080} |
| `kind` | {'str': 1080} |
| `source` | {'str': 1080} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5075 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
