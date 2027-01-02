# sandbox_telemetry_parse — 2027-01-02 05:41:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7291069 lines=10417
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4703 |
| `process_role_sample` | 4703 |
| `store_fuse_start` | 999 |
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
| `chromeBrowserPssKb` | {'int': 4703} |
| `chromeGpuPssKb` | {'int': 4703} |
| `chromeOtherPssKb` | {'int': 4703} |
| `chromeProcesses` | {'int': 4703} |
| `chromeProfiles` | {'int': 4703} |
| `chromeRendererMaxPssKb` | {'int': 4703} |
| `chromeRendererPssKb` | {'int': 4703} |
| `chromeRenderers` | {'int': 4703} |
| `chromeTabs` | {'int': 4703} |
| `chromeTabsProbedProfiles` | {'int': 4703} |
| `chromeUtilityPssKb` | {'int': 4703} |
| `desktopPssKb` | {'int': 4703} |
| `hostPssKb` | {'int': 4703} |
| `initMode` | {'str': 4703} |
| `kind` | {'str': 4703} |
| `memAvailableKb` | {'int': 4703} |
| `memTotalKb` | {'int': 4703} |
| `memoryTuning` | {'bool': 4703} |
| `otherPssKb` | {'int': 4703} |
| `processes` | {'int': 4703} |
| `pssFallbackProcesses` | {'int': 4703} |
| `pssShmemKb` | {'int': 4703} |
| `shmemKb` | {'int': 4703} |
| `systemdProcesses` | {'int': 4703} |
| `systemdPssKb` | {'int': 4703} |
| `tmpfsDevShmKb` | {'int': 4703} |
| `tmpfsOtherKb` | {'int': 4703} |
| `tmpfsRunKb` | {'int': 4703} |
| `tmpfsRunUserKb` | {'int': 4703} |
| `tmpfsTailnetKb` | {'int': 4703} |
| `tmpfsTotalUsedKb` | {'int': 4703} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4703} |
| `boundedLogPssKb` | {'int': 4703} |
| `boxNodeOtherPssKb` | {'int': 4703} |
| `boxSystemPssKb` | {'int': 4703} |
| `cookiePersistPssKb` | {'int': 4703} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4703} |
| `desktopOtherPssKb` | {'int': 4703} |
| `egressTunnelPssKb` | {'int': 4703} |
| `execDaemonPrimaryPssKb` | {'int': 4703} |
| `execDaemonWindowProcesses` | {'int': 4703} |
| `execDaemonWindowPssKb` | {'int': 4703} |
| `exitWatchPssKb` | {'int': 4703} |
| `kind` | {'str': 4703} |
| `memoryTuning` | {'bool': 4703} |
| `memoryWatchPssKb` | {'int': 4703} |
| `picomPssKb` | {'int': 4703} |
| `playwrightServerPssKb` | {'int': 4703} |
| `playwrightWorkerPssKb` | {'int': 4703} |
| `sandHostPssKb` | {'int': 4703} |
| `sessionSyncPssKb` | {'int': 4703} |
| `storeFusePssKb` | {'int': 4703} |
| `supervisorPssKb` | {'int': 4703} |
| `systemdJournaldPssKb` | {'int': 4703} |
| `systemdOtherPssKb` | {'int': 4703} |
| `trustAnchorsPssKb` | {'int': 4703} |
| `uaGovernorPssKb` | {'int': 4703} |
| `unrecognizedNodeProcesses` | {'int': 4703} |
| `unrecognizedNodePssKb` | {'int': 4703} |
| `unrecognizedOtherPssKb` | {'int': 4703} |
| `webBotAuthPssKb` | {'int': 4703} |
| `websockifyPssKb` | {'int': 4703} |
| `windowRouterPssKb` | {'int': 4703} |
| `x11vncPssKb` | {'int': 4703} |
| `xfcePanelPssKb` | {'int': 4703} |
| `xfwm4PssKb` | {'int': 4703} |
| `xvfbPssKb` | {'int': 4703} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 999} |
| `kind` | {'str': 999} |
| `source` | {'str': 999} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4703 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
