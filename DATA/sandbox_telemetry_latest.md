# sandbox_telemetry_parse — 2027-01-02 11:24:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7670722 lines=10957
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4948 |
| `process_role_sample` | 4948 |
| `store_fuse_start` | 1049 |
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
| `chromeBrowserPssKb` | {'int': 4948} |
| `chromeGpuPssKb` | {'int': 4948} |
| `chromeOtherPssKb` | {'int': 4948} |
| `chromeProcesses` | {'int': 4948} |
| `chromeProfiles` | {'int': 4948} |
| `chromeRendererMaxPssKb` | {'int': 4948} |
| `chromeRendererPssKb` | {'int': 4948} |
| `chromeRenderers` | {'int': 4948} |
| `chromeTabs` | {'int': 4948} |
| `chromeTabsProbedProfiles` | {'int': 4948} |
| `chromeUtilityPssKb` | {'int': 4948} |
| `desktopPssKb` | {'int': 4948} |
| `hostPssKb` | {'int': 4948} |
| `initMode` | {'str': 4948} |
| `kind` | {'str': 4948} |
| `memAvailableKb` | {'int': 4948} |
| `memTotalKb` | {'int': 4948} |
| `memoryTuning` | {'bool': 4948} |
| `otherPssKb` | {'int': 4948} |
| `processes` | {'int': 4948} |
| `pssFallbackProcesses` | {'int': 4948} |
| `pssShmemKb` | {'int': 4948} |
| `shmemKb` | {'int': 4948} |
| `systemdProcesses` | {'int': 4948} |
| `systemdPssKb` | {'int': 4948} |
| `tmpfsDevShmKb` | {'int': 4948} |
| `tmpfsOtherKb` | {'int': 4948} |
| `tmpfsRunKb` | {'int': 4948} |
| `tmpfsRunUserKb` | {'int': 4948} |
| `tmpfsTailnetKb` | {'int': 4948} |
| `tmpfsTotalUsedKb` | {'int': 4948} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4948} |
| `boundedLogPssKb` | {'int': 4948} |
| `boxNodeOtherPssKb` | {'int': 4948} |
| `boxSystemPssKb` | {'int': 4948} |
| `cookiePersistPssKb` | {'int': 4948} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4948} |
| `desktopOtherPssKb` | {'int': 4948} |
| `egressTunnelPssKb` | {'int': 4948} |
| `execDaemonPrimaryPssKb` | {'int': 4948} |
| `execDaemonWindowProcesses` | {'int': 4948} |
| `execDaemonWindowPssKb` | {'int': 4948} |
| `exitWatchPssKb` | {'int': 4948} |
| `kind` | {'str': 4948} |
| `memoryTuning` | {'bool': 4948} |
| `memoryWatchPssKb` | {'int': 4948} |
| `picomPssKb` | {'int': 4948} |
| `playwrightServerPssKb` | {'int': 4948} |
| `playwrightWorkerPssKb` | {'int': 4948} |
| `sandHostPssKb` | {'int': 4948} |
| `sessionSyncPssKb` | {'int': 4948} |
| `storeFusePssKb` | {'int': 4948} |
| `supervisorPssKb` | {'int': 4948} |
| `systemdJournaldPssKb` | {'int': 4948} |
| `systemdOtherPssKb` | {'int': 4948} |
| `trustAnchorsPssKb` | {'int': 4948} |
| `uaGovernorPssKb` | {'int': 4948} |
| `unrecognizedNodeProcesses` | {'int': 4948} |
| `unrecognizedNodePssKb` | {'int': 4948} |
| `unrecognizedOtherPssKb` | {'int': 4948} |
| `webBotAuthPssKb` | {'int': 4948} |
| `websockifyPssKb` | {'int': 4948} |
| `windowRouterPssKb` | {'int': 4948} |
| `x11vncPssKb` | {'int': 4948} |
| `xfcePanelPssKb` | {'int': 4948} |
| `xfwm4PssKb` | {'int': 4948} |
| `xvfbPssKb` | {'int': 4948} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1049} |
| `kind` | {'str': 1049} |
| `source` | {'str': 1049} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4948 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
