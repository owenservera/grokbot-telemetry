# sandbox_telemetry_parse — 2027-01-02 01:03:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6982585 lines=9977
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4504 |
| `process_role_sample` | 4504 |
| `store_fuse_start` | 957 |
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
| `chromeBrowserPssKb` | {'int': 4504} |
| `chromeGpuPssKb` | {'int': 4504} |
| `chromeOtherPssKb` | {'int': 4504} |
| `chromeProcesses` | {'int': 4504} |
| `chromeProfiles` | {'int': 4504} |
| `chromeRendererMaxPssKb` | {'int': 4504} |
| `chromeRendererPssKb` | {'int': 4504} |
| `chromeRenderers` | {'int': 4504} |
| `chromeTabs` | {'int': 4504} |
| `chromeTabsProbedProfiles` | {'int': 4504} |
| `chromeUtilityPssKb` | {'int': 4504} |
| `desktopPssKb` | {'int': 4504} |
| `hostPssKb` | {'int': 4504} |
| `initMode` | {'str': 4504} |
| `kind` | {'str': 4504} |
| `memAvailableKb` | {'int': 4504} |
| `memTotalKb` | {'int': 4504} |
| `memoryTuning` | {'bool': 4504} |
| `otherPssKb` | {'int': 4504} |
| `processes` | {'int': 4504} |
| `pssFallbackProcesses` | {'int': 4504} |
| `pssShmemKb` | {'int': 4504} |
| `shmemKb` | {'int': 4504} |
| `systemdProcesses` | {'int': 4504} |
| `systemdPssKb` | {'int': 4504} |
| `tmpfsDevShmKb` | {'int': 4504} |
| `tmpfsOtherKb` | {'int': 4504} |
| `tmpfsRunKb` | {'int': 4504} |
| `tmpfsRunUserKb` | {'int': 4504} |
| `tmpfsTailnetKb` | {'int': 4504} |
| `tmpfsTotalUsedKb` | {'int': 4504} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4504} |
| `boundedLogPssKb` | {'int': 4504} |
| `boxNodeOtherPssKb` | {'int': 4504} |
| `boxSystemPssKb` | {'int': 4504} |
| `cookiePersistPssKb` | {'int': 4504} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4504} |
| `desktopOtherPssKb` | {'int': 4504} |
| `egressTunnelPssKb` | {'int': 4504} |
| `execDaemonPrimaryPssKb` | {'int': 4504} |
| `execDaemonWindowProcesses` | {'int': 4504} |
| `execDaemonWindowPssKb` | {'int': 4504} |
| `exitWatchPssKb` | {'int': 4504} |
| `kind` | {'str': 4504} |
| `memoryTuning` | {'bool': 4504} |
| `memoryWatchPssKb` | {'int': 4504} |
| `picomPssKb` | {'int': 4504} |
| `playwrightServerPssKb` | {'int': 4504} |
| `playwrightWorkerPssKb` | {'int': 4504} |
| `sandHostPssKb` | {'int': 4504} |
| `sessionSyncPssKb` | {'int': 4504} |
| `storeFusePssKb` | {'int': 4504} |
| `supervisorPssKb` | {'int': 4504} |
| `systemdJournaldPssKb` | {'int': 4504} |
| `systemdOtherPssKb` | {'int': 4504} |
| `trustAnchorsPssKb` | {'int': 4504} |
| `uaGovernorPssKb` | {'int': 4504} |
| `unrecognizedNodeProcesses` | {'int': 4504} |
| `unrecognizedNodePssKb` | {'int': 4504} |
| `unrecognizedOtherPssKb` | {'int': 4504} |
| `webBotAuthPssKb` | {'int': 4504} |
| `websockifyPssKb` | {'int': 4504} |
| `windowRouterPssKb` | {'int': 4504} |
| `x11vncPssKb` | {'int': 4504} |
| `xfcePanelPssKb` | {'int': 4504} |
| `xfwm4PssKb` | {'int': 4504} |
| `xvfbPssKb` | {'int': 4504} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 957} |
| `kind` | {'str': 957} |
| `source` | {'str': 957} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4504 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
