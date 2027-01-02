# sandbox_telemetry_parse — 2027-01-02 06:01:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7309768 lines=10445
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4715 |
| `process_role_sample` | 4715 |
| `store_fuse_start` | 1003 |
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
| `chromeBrowserPssKb` | {'int': 4715} |
| `chromeGpuPssKb` | {'int': 4715} |
| `chromeOtherPssKb` | {'int': 4715} |
| `chromeProcesses` | {'int': 4715} |
| `chromeProfiles` | {'int': 4715} |
| `chromeRendererMaxPssKb` | {'int': 4715} |
| `chromeRendererPssKb` | {'int': 4715} |
| `chromeRenderers` | {'int': 4715} |
| `chromeTabs` | {'int': 4715} |
| `chromeTabsProbedProfiles` | {'int': 4715} |
| `chromeUtilityPssKb` | {'int': 4715} |
| `desktopPssKb` | {'int': 4715} |
| `hostPssKb` | {'int': 4715} |
| `initMode` | {'str': 4715} |
| `kind` | {'str': 4715} |
| `memAvailableKb` | {'int': 4715} |
| `memTotalKb` | {'int': 4715} |
| `memoryTuning` | {'bool': 4715} |
| `otherPssKb` | {'int': 4715} |
| `processes` | {'int': 4715} |
| `pssFallbackProcesses` | {'int': 4715} |
| `pssShmemKb` | {'int': 4715} |
| `shmemKb` | {'int': 4715} |
| `systemdProcesses` | {'int': 4715} |
| `systemdPssKb` | {'int': 4715} |
| `tmpfsDevShmKb` | {'int': 4715} |
| `tmpfsOtherKb` | {'int': 4715} |
| `tmpfsRunKb` | {'int': 4715} |
| `tmpfsRunUserKb` | {'int': 4715} |
| `tmpfsTailnetKb` | {'int': 4715} |
| `tmpfsTotalUsedKb` | {'int': 4715} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4715} |
| `boundedLogPssKb` | {'int': 4715} |
| `boxNodeOtherPssKb` | {'int': 4715} |
| `boxSystemPssKb` | {'int': 4715} |
| `cookiePersistPssKb` | {'int': 4715} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4715} |
| `desktopOtherPssKb` | {'int': 4715} |
| `egressTunnelPssKb` | {'int': 4715} |
| `execDaemonPrimaryPssKb` | {'int': 4715} |
| `execDaemonWindowProcesses` | {'int': 4715} |
| `execDaemonWindowPssKb` | {'int': 4715} |
| `exitWatchPssKb` | {'int': 4715} |
| `kind` | {'str': 4715} |
| `memoryTuning` | {'bool': 4715} |
| `memoryWatchPssKb` | {'int': 4715} |
| `picomPssKb` | {'int': 4715} |
| `playwrightServerPssKb` | {'int': 4715} |
| `playwrightWorkerPssKb` | {'int': 4715} |
| `sandHostPssKb` | {'int': 4715} |
| `sessionSyncPssKb` | {'int': 4715} |
| `storeFusePssKb` | {'int': 4715} |
| `supervisorPssKb` | {'int': 4715} |
| `systemdJournaldPssKb` | {'int': 4715} |
| `systemdOtherPssKb` | {'int': 4715} |
| `trustAnchorsPssKb` | {'int': 4715} |
| `uaGovernorPssKb` | {'int': 4715} |
| `unrecognizedNodeProcesses` | {'int': 4715} |
| `unrecognizedNodePssKb` | {'int': 4715} |
| `unrecognizedOtherPssKb` | {'int': 4715} |
| `webBotAuthPssKb` | {'int': 4715} |
| `websockifyPssKb` | {'int': 4715} |
| `windowRouterPssKb` | {'int': 4715} |
| `x11vncPssKb` | {'int': 4715} |
| `xfcePanelPssKb` | {'int': 4715} |
| `xfwm4PssKb` | {'int': 4715} |
| `xvfbPssKb` | {'int': 4715} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1003} |
| `kind` | {'str': 1003} |
| `source` | {'str': 1003} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4715 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
