# sandbox_telemetry_parse — 2027-01-02 02:13:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7070692 lines=10100
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4561 |
| `process_role_sample` | 4561 |
| `store_fuse_start` | 966 |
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
| `chromeBrowserPssKb` | {'int': 4561} |
| `chromeGpuPssKb` | {'int': 4561} |
| `chromeOtherPssKb` | {'int': 4561} |
| `chromeProcesses` | {'int': 4561} |
| `chromeProfiles` | {'int': 4561} |
| `chromeRendererMaxPssKb` | {'int': 4561} |
| `chromeRendererPssKb` | {'int': 4561} |
| `chromeRenderers` | {'int': 4561} |
| `chromeTabs` | {'int': 4561} |
| `chromeTabsProbedProfiles` | {'int': 4561} |
| `chromeUtilityPssKb` | {'int': 4561} |
| `desktopPssKb` | {'int': 4561} |
| `hostPssKb` | {'int': 4561} |
| `initMode` | {'str': 4561} |
| `kind` | {'str': 4561} |
| `memAvailableKb` | {'int': 4561} |
| `memTotalKb` | {'int': 4561} |
| `memoryTuning` | {'bool': 4561} |
| `otherPssKb` | {'int': 4561} |
| `processes` | {'int': 4561} |
| `pssFallbackProcesses` | {'int': 4561} |
| `pssShmemKb` | {'int': 4561} |
| `shmemKb` | {'int': 4561} |
| `systemdProcesses` | {'int': 4561} |
| `systemdPssKb` | {'int': 4561} |
| `tmpfsDevShmKb` | {'int': 4561} |
| `tmpfsOtherKb` | {'int': 4561} |
| `tmpfsRunKb` | {'int': 4561} |
| `tmpfsRunUserKb` | {'int': 4561} |
| `tmpfsTailnetKb` | {'int': 4561} |
| `tmpfsTotalUsedKb` | {'int': 4561} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4561} |
| `boundedLogPssKb` | {'int': 4561} |
| `boxNodeOtherPssKb` | {'int': 4561} |
| `boxSystemPssKb` | {'int': 4561} |
| `cookiePersistPssKb` | {'int': 4561} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4561} |
| `desktopOtherPssKb` | {'int': 4561} |
| `egressTunnelPssKb` | {'int': 4561} |
| `execDaemonPrimaryPssKb` | {'int': 4561} |
| `execDaemonWindowProcesses` | {'int': 4561} |
| `execDaemonWindowPssKb` | {'int': 4561} |
| `exitWatchPssKb` | {'int': 4561} |
| `kind` | {'str': 4561} |
| `memoryTuning` | {'bool': 4561} |
| `memoryWatchPssKb` | {'int': 4561} |
| `picomPssKb` | {'int': 4561} |
| `playwrightServerPssKb` | {'int': 4561} |
| `playwrightWorkerPssKb` | {'int': 4561} |
| `sandHostPssKb` | {'int': 4561} |
| `sessionSyncPssKb` | {'int': 4561} |
| `storeFusePssKb` | {'int': 4561} |
| `supervisorPssKb` | {'int': 4561} |
| `systemdJournaldPssKb` | {'int': 4561} |
| `systemdOtherPssKb` | {'int': 4561} |
| `trustAnchorsPssKb` | {'int': 4561} |
| `uaGovernorPssKb` | {'int': 4561} |
| `unrecognizedNodeProcesses` | {'int': 4561} |
| `unrecognizedNodePssKb` | {'int': 4561} |
| `unrecognizedOtherPssKb` | {'int': 4561} |
| `webBotAuthPssKb` | {'int': 4561} |
| `websockifyPssKb` | {'int': 4561} |
| `windowRouterPssKb` | {'int': 4561} |
| `x11vncPssKb` | {'int': 4561} |
| `xfcePanelPssKb` | {'int': 4561} |
| `xfwm4PssKb` | {'int': 4561} |
| `xvfbPssKb` | {'int': 4561} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 966} |
| `kind` | {'str': 966} |
| `source` | {'str': 966} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4561 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
