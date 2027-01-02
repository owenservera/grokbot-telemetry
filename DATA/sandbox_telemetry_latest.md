# sandbox_telemetry_parse — 2027-01-02 03:17:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7132953 lines=10192
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4601 |
| `process_role_sample` | 4601 |
| `store_fuse_start` | 978 |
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
| `chromeBrowserPssKb` | {'int': 4601} |
| `chromeGpuPssKb` | {'int': 4601} |
| `chromeOtherPssKb` | {'int': 4601} |
| `chromeProcesses` | {'int': 4601} |
| `chromeProfiles` | {'int': 4601} |
| `chromeRendererMaxPssKb` | {'int': 4601} |
| `chromeRendererPssKb` | {'int': 4601} |
| `chromeRenderers` | {'int': 4601} |
| `chromeTabs` | {'int': 4601} |
| `chromeTabsProbedProfiles` | {'int': 4601} |
| `chromeUtilityPssKb` | {'int': 4601} |
| `desktopPssKb` | {'int': 4601} |
| `hostPssKb` | {'int': 4601} |
| `initMode` | {'str': 4601} |
| `kind` | {'str': 4601} |
| `memAvailableKb` | {'int': 4601} |
| `memTotalKb` | {'int': 4601} |
| `memoryTuning` | {'bool': 4601} |
| `otherPssKb` | {'int': 4601} |
| `processes` | {'int': 4601} |
| `pssFallbackProcesses` | {'int': 4601} |
| `pssShmemKb` | {'int': 4601} |
| `shmemKb` | {'int': 4601} |
| `systemdProcesses` | {'int': 4601} |
| `systemdPssKb` | {'int': 4601} |
| `tmpfsDevShmKb` | {'int': 4601} |
| `tmpfsOtherKb` | {'int': 4601} |
| `tmpfsRunKb` | {'int': 4601} |
| `tmpfsRunUserKb` | {'int': 4601} |
| `tmpfsTailnetKb` | {'int': 4601} |
| `tmpfsTotalUsedKb` | {'int': 4601} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4601} |
| `boundedLogPssKb` | {'int': 4601} |
| `boxNodeOtherPssKb` | {'int': 4601} |
| `boxSystemPssKb` | {'int': 4601} |
| `cookiePersistPssKb` | {'int': 4601} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4601} |
| `desktopOtherPssKb` | {'int': 4601} |
| `egressTunnelPssKb` | {'int': 4601} |
| `execDaemonPrimaryPssKb` | {'int': 4601} |
| `execDaemonWindowProcesses` | {'int': 4601} |
| `execDaemonWindowPssKb` | {'int': 4601} |
| `exitWatchPssKb` | {'int': 4601} |
| `kind` | {'str': 4601} |
| `memoryTuning` | {'bool': 4601} |
| `memoryWatchPssKb` | {'int': 4601} |
| `picomPssKb` | {'int': 4601} |
| `playwrightServerPssKb` | {'int': 4601} |
| `playwrightWorkerPssKb` | {'int': 4601} |
| `sandHostPssKb` | {'int': 4601} |
| `sessionSyncPssKb` | {'int': 4601} |
| `storeFusePssKb` | {'int': 4601} |
| `supervisorPssKb` | {'int': 4601} |
| `systemdJournaldPssKb` | {'int': 4601} |
| `systemdOtherPssKb` | {'int': 4601} |
| `trustAnchorsPssKb` | {'int': 4601} |
| `uaGovernorPssKb` | {'int': 4601} |
| `unrecognizedNodeProcesses` | {'int': 4601} |
| `unrecognizedNodePssKb` | {'int': 4601} |
| `unrecognizedOtherPssKb` | {'int': 4601} |
| `webBotAuthPssKb` | {'int': 4601} |
| `websockifyPssKb` | {'int': 4601} |
| `windowRouterPssKb` | {'int': 4601} |
| `x11vncPssKb` | {'int': 4601} |
| `xfcePanelPssKb` | {'int': 4601} |
| `xfwm4PssKb` | {'int': 4601} |
| `xvfbPssKb` | {'int': 4601} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 978} |
| `kind` | {'str': 978} |
| `source` | {'str': 978} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4601 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
