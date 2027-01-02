# sandbox_telemetry_parse — 2027-01-02 01:28:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7010570 lines=10018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4522 |
| `process_role_sample` | 4522 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4522} |
| `chromeGpuPssKb` | {'int': 4522} |
| `chromeOtherPssKb` | {'int': 4522} |
| `chromeProcesses` | {'int': 4522} |
| `chromeProfiles` | {'int': 4522} |
| `chromeRendererMaxPssKb` | {'int': 4522} |
| `chromeRendererPssKb` | {'int': 4522} |
| `chromeRenderers` | {'int': 4522} |
| `chromeTabs` | {'int': 4522} |
| `chromeTabsProbedProfiles` | {'int': 4522} |
| `chromeUtilityPssKb` | {'int': 4522} |
| `desktopPssKb` | {'int': 4522} |
| `hostPssKb` | {'int': 4522} |
| `initMode` | {'str': 4522} |
| `kind` | {'str': 4522} |
| `memAvailableKb` | {'int': 4522} |
| `memTotalKb` | {'int': 4522} |
| `memoryTuning` | {'bool': 4522} |
| `otherPssKb` | {'int': 4522} |
| `processes` | {'int': 4522} |
| `pssFallbackProcesses` | {'int': 4522} |
| `pssShmemKb` | {'int': 4522} |
| `shmemKb` | {'int': 4522} |
| `systemdProcesses` | {'int': 4522} |
| `systemdPssKb` | {'int': 4522} |
| `tmpfsDevShmKb` | {'int': 4522} |
| `tmpfsOtherKb` | {'int': 4522} |
| `tmpfsRunKb` | {'int': 4522} |
| `tmpfsRunUserKb` | {'int': 4522} |
| `tmpfsTailnetKb` | {'int': 4522} |
| `tmpfsTotalUsedKb` | {'int': 4522} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4522} |
| `boundedLogPssKb` | {'int': 4522} |
| `boxNodeOtherPssKb` | {'int': 4522} |
| `boxSystemPssKb` | {'int': 4522} |
| `cookiePersistPssKb` | {'int': 4522} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4522} |
| `desktopOtherPssKb` | {'int': 4522} |
| `egressTunnelPssKb` | {'int': 4522} |
| `execDaemonPrimaryPssKb` | {'int': 4522} |
| `execDaemonWindowProcesses` | {'int': 4522} |
| `execDaemonWindowPssKb` | {'int': 4522} |
| `exitWatchPssKb` | {'int': 4522} |
| `kind` | {'str': 4522} |
| `memoryTuning` | {'bool': 4522} |
| `memoryWatchPssKb` | {'int': 4522} |
| `picomPssKb` | {'int': 4522} |
| `playwrightServerPssKb` | {'int': 4522} |
| `playwrightWorkerPssKb` | {'int': 4522} |
| `sandHostPssKb` | {'int': 4522} |
| `sessionSyncPssKb` | {'int': 4522} |
| `storeFusePssKb` | {'int': 4522} |
| `supervisorPssKb` | {'int': 4522} |
| `systemdJournaldPssKb` | {'int': 4522} |
| `systemdOtherPssKb` | {'int': 4522} |
| `trustAnchorsPssKb` | {'int': 4522} |
| `uaGovernorPssKb` | {'int': 4522} |
| `unrecognizedNodeProcesses` | {'int': 4522} |
| `unrecognizedNodePssKb` | {'int': 4522} |
| `unrecognizedOtherPssKb` | {'int': 4522} |
| `webBotAuthPssKb` | {'int': 4522} |
| `websockifyPssKb` | {'int': 4522} |
| `windowRouterPssKb` | {'int': 4522} |
| `x11vncPssKb` | {'int': 4522} |
| `xfcePanelPssKb` | {'int': 4522} |
| `xfwm4PssKb` | {'int': 4522} |
| `xvfbPssKb` | {'int': 4522} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4522 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
