# sandbox_telemetry_parse — 2027-01-02 08:24:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7469404 lines=10672
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4818 |
| `process_role_sample` | 4818 |
| `store_fuse_start` | 1024 |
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
| `chromeBrowserPssKb` | {'int': 4818} |
| `chromeGpuPssKb` | {'int': 4818} |
| `chromeOtherPssKb` | {'int': 4818} |
| `chromeProcesses` | {'int': 4818} |
| `chromeProfiles` | {'int': 4818} |
| `chromeRendererMaxPssKb` | {'int': 4818} |
| `chromeRendererPssKb` | {'int': 4818} |
| `chromeRenderers` | {'int': 4818} |
| `chromeTabs` | {'int': 4818} |
| `chromeTabsProbedProfiles` | {'int': 4818} |
| `chromeUtilityPssKb` | {'int': 4818} |
| `desktopPssKb` | {'int': 4818} |
| `hostPssKb` | {'int': 4818} |
| `initMode` | {'str': 4818} |
| `kind` | {'str': 4818} |
| `memAvailableKb` | {'int': 4818} |
| `memTotalKb` | {'int': 4818} |
| `memoryTuning` | {'bool': 4818} |
| `otherPssKb` | {'int': 4818} |
| `processes` | {'int': 4818} |
| `pssFallbackProcesses` | {'int': 4818} |
| `pssShmemKb` | {'int': 4818} |
| `shmemKb` | {'int': 4818} |
| `systemdProcesses` | {'int': 4818} |
| `systemdPssKb` | {'int': 4818} |
| `tmpfsDevShmKb` | {'int': 4818} |
| `tmpfsOtherKb` | {'int': 4818} |
| `tmpfsRunKb` | {'int': 4818} |
| `tmpfsRunUserKb` | {'int': 4818} |
| `tmpfsTailnetKb` | {'int': 4818} |
| `tmpfsTotalUsedKb` | {'int': 4818} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4818} |
| `boundedLogPssKb` | {'int': 4818} |
| `boxNodeOtherPssKb` | {'int': 4818} |
| `boxSystemPssKb` | {'int': 4818} |
| `cookiePersistPssKb` | {'int': 4818} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4818} |
| `desktopOtherPssKb` | {'int': 4818} |
| `egressTunnelPssKb` | {'int': 4818} |
| `execDaemonPrimaryPssKb` | {'int': 4818} |
| `execDaemonWindowProcesses` | {'int': 4818} |
| `execDaemonWindowPssKb` | {'int': 4818} |
| `exitWatchPssKb` | {'int': 4818} |
| `kind` | {'str': 4818} |
| `memoryTuning` | {'bool': 4818} |
| `memoryWatchPssKb` | {'int': 4818} |
| `picomPssKb` | {'int': 4818} |
| `playwrightServerPssKb` | {'int': 4818} |
| `playwrightWorkerPssKb` | {'int': 4818} |
| `sandHostPssKb` | {'int': 4818} |
| `sessionSyncPssKb` | {'int': 4818} |
| `storeFusePssKb` | {'int': 4818} |
| `supervisorPssKb` | {'int': 4818} |
| `systemdJournaldPssKb` | {'int': 4818} |
| `systemdOtherPssKb` | {'int': 4818} |
| `trustAnchorsPssKb` | {'int': 4818} |
| `uaGovernorPssKb` | {'int': 4818} |
| `unrecognizedNodeProcesses` | {'int': 4818} |
| `unrecognizedNodePssKb` | {'int': 4818} |
| `unrecognizedOtherPssKb` | {'int': 4818} |
| `webBotAuthPssKb` | {'int': 4818} |
| `websockifyPssKb` | {'int': 4818} |
| `windowRouterPssKb` | {'int': 4818} |
| `x11vncPssKb` | {'int': 4818} |
| `xfcePanelPssKb` | {'int': 4818} |
| `xfwm4PssKb` | {'int': 4818} |
| `xvfbPssKb` | {'int': 4818} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4818 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
