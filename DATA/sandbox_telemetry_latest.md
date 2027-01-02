# sandbox_telemetry_parse — 2027-01-02 01:38:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7021386 lines=10033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4529 |
| `process_role_sample` | 4529 |
| `store_fuse_start` | 963 |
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
| `chromeBrowserPssKb` | {'int': 4529} |
| `chromeGpuPssKb` | {'int': 4529} |
| `chromeOtherPssKb` | {'int': 4529} |
| `chromeProcesses` | {'int': 4529} |
| `chromeProfiles` | {'int': 4529} |
| `chromeRendererMaxPssKb` | {'int': 4529} |
| `chromeRendererPssKb` | {'int': 4529} |
| `chromeRenderers` | {'int': 4529} |
| `chromeTabs` | {'int': 4529} |
| `chromeTabsProbedProfiles` | {'int': 4529} |
| `chromeUtilityPssKb` | {'int': 4529} |
| `desktopPssKb` | {'int': 4529} |
| `hostPssKb` | {'int': 4529} |
| `initMode` | {'str': 4529} |
| `kind` | {'str': 4529} |
| `memAvailableKb` | {'int': 4529} |
| `memTotalKb` | {'int': 4529} |
| `memoryTuning` | {'bool': 4529} |
| `otherPssKb` | {'int': 4529} |
| `processes` | {'int': 4529} |
| `pssFallbackProcesses` | {'int': 4529} |
| `pssShmemKb` | {'int': 4529} |
| `shmemKb` | {'int': 4529} |
| `systemdProcesses` | {'int': 4529} |
| `systemdPssKb` | {'int': 4529} |
| `tmpfsDevShmKb` | {'int': 4529} |
| `tmpfsOtherKb` | {'int': 4529} |
| `tmpfsRunKb` | {'int': 4529} |
| `tmpfsRunUserKb` | {'int': 4529} |
| `tmpfsTailnetKb` | {'int': 4529} |
| `tmpfsTotalUsedKb` | {'int': 4529} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4529} |
| `boundedLogPssKb` | {'int': 4529} |
| `boxNodeOtherPssKb` | {'int': 4529} |
| `boxSystemPssKb` | {'int': 4529} |
| `cookiePersistPssKb` | {'int': 4529} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4529} |
| `desktopOtherPssKb` | {'int': 4529} |
| `egressTunnelPssKb` | {'int': 4529} |
| `execDaemonPrimaryPssKb` | {'int': 4529} |
| `execDaemonWindowProcesses` | {'int': 4529} |
| `execDaemonWindowPssKb` | {'int': 4529} |
| `exitWatchPssKb` | {'int': 4529} |
| `kind` | {'str': 4529} |
| `memoryTuning` | {'bool': 4529} |
| `memoryWatchPssKb` | {'int': 4529} |
| `picomPssKb` | {'int': 4529} |
| `playwrightServerPssKb` | {'int': 4529} |
| `playwrightWorkerPssKb` | {'int': 4529} |
| `sandHostPssKb` | {'int': 4529} |
| `sessionSyncPssKb` | {'int': 4529} |
| `storeFusePssKb` | {'int': 4529} |
| `supervisorPssKb` | {'int': 4529} |
| `systemdJournaldPssKb` | {'int': 4529} |
| `systemdOtherPssKb` | {'int': 4529} |
| `trustAnchorsPssKb` | {'int': 4529} |
| `uaGovernorPssKb` | {'int': 4529} |
| `unrecognizedNodeProcesses` | {'int': 4529} |
| `unrecognizedNodePssKb` | {'int': 4529} |
| `unrecognizedOtherPssKb` | {'int': 4529} |
| `webBotAuthPssKb` | {'int': 4529} |
| `websockifyPssKb` | {'int': 4529} |
| `windowRouterPssKb` | {'int': 4529} |
| `x11vncPssKb` | {'int': 4529} |
| `xfcePanelPssKb` | {'int': 4529} |
| `xfwm4PssKb` | {'int': 4529} |
| `xvfbPssKb` | {'int': 4529} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 963} |
| `kind` | {'str': 963} |
| `source` | {'str': 963} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4529 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
