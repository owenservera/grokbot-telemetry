# sandbox_telemetry_parse — 2027-01-02 04:31:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7215039 lines=10308
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4654 |
| `process_role_sample` | 4654 |
| `store_fuse_start` | 988 |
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
| `chromeBrowserPssKb` | {'int': 4654} |
| `chromeGpuPssKb` | {'int': 4654} |
| `chromeOtherPssKb` | {'int': 4654} |
| `chromeProcesses` | {'int': 4654} |
| `chromeProfiles` | {'int': 4654} |
| `chromeRendererMaxPssKb` | {'int': 4654} |
| `chromeRendererPssKb` | {'int': 4654} |
| `chromeRenderers` | {'int': 4654} |
| `chromeTabs` | {'int': 4654} |
| `chromeTabsProbedProfiles` | {'int': 4654} |
| `chromeUtilityPssKb` | {'int': 4654} |
| `desktopPssKb` | {'int': 4654} |
| `hostPssKb` | {'int': 4654} |
| `initMode` | {'str': 4654} |
| `kind` | {'str': 4654} |
| `memAvailableKb` | {'int': 4654} |
| `memTotalKb` | {'int': 4654} |
| `memoryTuning` | {'bool': 4654} |
| `otherPssKb` | {'int': 4654} |
| `processes` | {'int': 4654} |
| `pssFallbackProcesses` | {'int': 4654} |
| `pssShmemKb` | {'int': 4654} |
| `shmemKb` | {'int': 4654} |
| `systemdProcesses` | {'int': 4654} |
| `systemdPssKb` | {'int': 4654} |
| `tmpfsDevShmKb` | {'int': 4654} |
| `tmpfsOtherKb` | {'int': 4654} |
| `tmpfsRunKb` | {'int': 4654} |
| `tmpfsRunUserKb` | {'int': 4654} |
| `tmpfsTailnetKb` | {'int': 4654} |
| `tmpfsTotalUsedKb` | {'int': 4654} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4654} |
| `boundedLogPssKb` | {'int': 4654} |
| `boxNodeOtherPssKb` | {'int': 4654} |
| `boxSystemPssKb` | {'int': 4654} |
| `cookiePersistPssKb` | {'int': 4654} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4654} |
| `desktopOtherPssKb` | {'int': 4654} |
| `egressTunnelPssKb` | {'int': 4654} |
| `execDaemonPrimaryPssKb` | {'int': 4654} |
| `execDaemonWindowProcesses` | {'int': 4654} |
| `execDaemonWindowPssKb` | {'int': 4654} |
| `exitWatchPssKb` | {'int': 4654} |
| `kind` | {'str': 4654} |
| `memoryTuning` | {'bool': 4654} |
| `memoryWatchPssKb` | {'int': 4654} |
| `picomPssKb` | {'int': 4654} |
| `playwrightServerPssKb` | {'int': 4654} |
| `playwrightWorkerPssKb` | {'int': 4654} |
| `sandHostPssKb` | {'int': 4654} |
| `sessionSyncPssKb` | {'int': 4654} |
| `storeFusePssKb` | {'int': 4654} |
| `supervisorPssKb` | {'int': 4654} |
| `systemdJournaldPssKb` | {'int': 4654} |
| `systemdOtherPssKb` | {'int': 4654} |
| `trustAnchorsPssKb` | {'int': 4654} |
| `uaGovernorPssKb` | {'int': 4654} |
| `unrecognizedNodeProcesses` | {'int': 4654} |
| `unrecognizedNodePssKb` | {'int': 4654} |
| `unrecognizedOtherPssKb` | {'int': 4654} |
| `webBotAuthPssKb` | {'int': 4654} |
| `websockifyPssKb` | {'int': 4654} |
| `windowRouterPssKb` | {'int': 4654} |
| `x11vncPssKb` | {'int': 4654} |
| `xfcePanelPssKb` | {'int': 4654} |
| `xfwm4PssKb` | {'int': 4654} |
| `xvfbPssKb` | {'int': 4654} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4654 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
