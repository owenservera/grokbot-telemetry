# sandbox_telemetry_parse — 2027-01-02 13:09:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7781026 lines=11117
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5019 |
| `process_role_sample` | 5019 |
| `store_fuse_start` | 1067 |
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
| `chromeBrowserPssKb` | {'int': 5019} |
| `chromeGpuPssKb` | {'int': 5019} |
| `chromeOtherPssKb` | {'int': 5019} |
| `chromeProcesses` | {'int': 5019} |
| `chromeProfiles` | {'int': 5019} |
| `chromeRendererMaxPssKb` | {'int': 5019} |
| `chromeRendererPssKb` | {'int': 5019} |
| `chromeRenderers` | {'int': 5019} |
| `chromeTabs` | {'int': 5019} |
| `chromeTabsProbedProfiles` | {'int': 5019} |
| `chromeUtilityPssKb` | {'int': 5019} |
| `desktopPssKb` | {'int': 5019} |
| `hostPssKb` | {'int': 5019} |
| `initMode` | {'str': 5019} |
| `kind` | {'str': 5019} |
| `memAvailableKb` | {'int': 5019} |
| `memTotalKb` | {'int': 5019} |
| `memoryTuning` | {'bool': 5019} |
| `otherPssKb` | {'int': 5019} |
| `processes` | {'int': 5019} |
| `pssFallbackProcesses` | {'int': 5019} |
| `pssShmemKb` | {'int': 5019} |
| `shmemKb` | {'int': 5019} |
| `systemdProcesses` | {'int': 5019} |
| `systemdPssKb` | {'int': 5019} |
| `tmpfsDevShmKb` | {'int': 5019} |
| `tmpfsOtherKb` | {'int': 5019} |
| `tmpfsRunKb` | {'int': 5019} |
| `tmpfsRunUserKb` | {'int': 5019} |
| `tmpfsTailnetKb` | {'int': 5019} |
| `tmpfsTotalUsedKb` | {'int': 5019} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5019} |
| `boundedLogPssKb` | {'int': 5019} |
| `boxNodeOtherPssKb` | {'int': 5019} |
| `boxSystemPssKb` | {'int': 5019} |
| `cookiePersistPssKb` | {'int': 5019} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5019} |
| `desktopOtherPssKb` | {'int': 5019} |
| `egressTunnelPssKb` | {'int': 5019} |
| `execDaemonPrimaryPssKb` | {'int': 5019} |
| `execDaemonWindowProcesses` | {'int': 5019} |
| `execDaemonWindowPssKb` | {'int': 5019} |
| `exitWatchPssKb` | {'int': 5019} |
| `kind` | {'str': 5019} |
| `memoryTuning` | {'bool': 5019} |
| `memoryWatchPssKb` | {'int': 5019} |
| `picomPssKb` | {'int': 5019} |
| `playwrightServerPssKb` | {'int': 5019} |
| `playwrightWorkerPssKb` | {'int': 5019} |
| `sandHostPssKb` | {'int': 5019} |
| `sessionSyncPssKb` | {'int': 5019} |
| `storeFusePssKb` | {'int': 5019} |
| `supervisorPssKb` | {'int': 5019} |
| `systemdJournaldPssKb` | {'int': 5019} |
| `systemdOtherPssKb` | {'int': 5019} |
| `trustAnchorsPssKb` | {'int': 5019} |
| `uaGovernorPssKb` | {'int': 5019} |
| `unrecognizedNodeProcesses` | {'int': 5019} |
| `unrecognizedNodePssKb` | {'int': 5019} |
| `unrecognizedOtherPssKb` | {'int': 5019} |
| `webBotAuthPssKb` | {'int': 5019} |
| `websockifyPssKb` | {'int': 5019} |
| `windowRouterPssKb` | {'int': 5019} |
| `x11vncPssKb` | {'int': 5019} |
| `xfcePanelPssKb` | {'int': 5019} |
| `xfwm4PssKb` | {'int': 5019} |
| `xvfbPssKb` | {'int': 5019} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1067} |
| `kind` | {'str': 1067} |
| `source` | {'str': 1067} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5019 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
