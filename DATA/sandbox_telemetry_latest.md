# sandbox_telemetry_parse — 2027-01-02 12:36:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7749953 lines=11072
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4999 |
| `process_role_sample` | 4999 |
| `store_fuse_start` | 1062 |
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
| `chromeBrowserPssKb` | {'int': 4999} |
| `chromeGpuPssKb` | {'int': 4999} |
| `chromeOtherPssKb` | {'int': 4999} |
| `chromeProcesses` | {'int': 4999} |
| `chromeProfiles` | {'int': 4999} |
| `chromeRendererMaxPssKb` | {'int': 4999} |
| `chromeRendererPssKb` | {'int': 4999} |
| `chromeRenderers` | {'int': 4999} |
| `chromeTabs` | {'int': 4999} |
| `chromeTabsProbedProfiles` | {'int': 4999} |
| `chromeUtilityPssKb` | {'int': 4999} |
| `desktopPssKb` | {'int': 4999} |
| `hostPssKb` | {'int': 4999} |
| `initMode` | {'str': 4999} |
| `kind` | {'str': 4999} |
| `memAvailableKb` | {'int': 4999} |
| `memTotalKb` | {'int': 4999} |
| `memoryTuning` | {'bool': 4999} |
| `otherPssKb` | {'int': 4999} |
| `processes` | {'int': 4999} |
| `pssFallbackProcesses` | {'int': 4999} |
| `pssShmemKb` | {'int': 4999} |
| `shmemKb` | {'int': 4999} |
| `systemdProcesses` | {'int': 4999} |
| `systemdPssKb` | {'int': 4999} |
| `tmpfsDevShmKb` | {'int': 4999} |
| `tmpfsOtherKb` | {'int': 4999} |
| `tmpfsRunKb` | {'int': 4999} |
| `tmpfsRunUserKb` | {'int': 4999} |
| `tmpfsTailnetKb` | {'int': 4999} |
| `tmpfsTotalUsedKb` | {'int': 4999} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4999} |
| `boundedLogPssKb` | {'int': 4999} |
| `boxNodeOtherPssKb` | {'int': 4999} |
| `boxSystemPssKb` | {'int': 4999} |
| `cookiePersistPssKb` | {'int': 4999} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4999} |
| `desktopOtherPssKb` | {'int': 4999} |
| `egressTunnelPssKb` | {'int': 4999} |
| `execDaemonPrimaryPssKb` | {'int': 4999} |
| `execDaemonWindowProcesses` | {'int': 4999} |
| `execDaemonWindowPssKb` | {'int': 4999} |
| `exitWatchPssKb` | {'int': 4999} |
| `kind` | {'str': 4999} |
| `memoryTuning` | {'bool': 4999} |
| `memoryWatchPssKb` | {'int': 4999} |
| `picomPssKb` | {'int': 4999} |
| `playwrightServerPssKb` | {'int': 4999} |
| `playwrightWorkerPssKb` | {'int': 4999} |
| `sandHostPssKb` | {'int': 4999} |
| `sessionSyncPssKb` | {'int': 4999} |
| `storeFusePssKb` | {'int': 4999} |
| `supervisorPssKb` | {'int': 4999} |
| `systemdJournaldPssKb` | {'int': 4999} |
| `systemdOtherPssKb` | {'int': 4999} |
| `trustAnchorsPssKb` | {'int': 4999} |
| `uaGovernorPssKb` | {'int': 4999} |
| `unrecognizedNodeProcesses` | {'int': 4999} |
| `unrecognizedNodePssKb` | {'int': 4999} |
| `unrecognizedOtherPssKb` | {'int': 4999} |
| `webBotAuthPssKb` | {'int': 4999} |
| `websockifyPssKb` | {'int': 4999} |
| `windowRouterPssKb` | {'int': 4999} |
| `x11vncPssKb` | {'int': 4999} |
| `xfcePanelPssKb` | {'int': 4999} |
| `xfwm4PssKb` | {'int': 4999} |
| `xvfbPssKb` | {'int': 4999} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1062} |
| `kind` | {'str': 1062} |
| `source` | {'str': 1062} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4999 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
