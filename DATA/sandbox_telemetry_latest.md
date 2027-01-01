# sandbox_telemetry_parse — 2027-01-01 02:23:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5532173 lines=7894
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3569 |
| `process_role_sample` | 3569 |
| `store_fuse_start` | 744 |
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
| `chromeBrowserPssKb` | {'int': 3569} |
| `chromeGpuPssKb` | {'int': 3569} |
| `chromeOtherPssKb` | {'int': 3569} |
| `chromeProcesses` | {'int': 3569} |
| `chromeProfiles` | {'int': 3569} |
| `chromeRendererMaxPssKb` | {'int': 3569} |
| `chromeRendererPssKb` | {'int': 3569} |
| `chromeRenderers` | {'int': 3569} |
| `chromeTabs` | {'int': 3569} |
| `chromeTabsProbedProfiles` | {'int': 3569} |
| `chromeUtilityPssKb` | {'int': 3569} |
| `desktopPssKb` | {'int': 3569} |
| `hostPssKb` | {'int': 3569} |
| `initMode` | {'str': 3569} |
| `kind` | {'str': 3569} |
| `memAvailableKb` | {'int': 3569} |
| `memTotalKb` | {'int': 3569} |
| `memoryTuning` | {'bool': 3569} |
| `otherPssKb` | {'int': 3569} |
| `processes` | {'int': 3569} |
| `pssFallbackProcesses` | {'int': 3569} |
| `pssShmemKb` | {'int': 3569} |
| `shmemKb` | {'int': 3569} |
| `systemdProcesses` | {'int': 3569} |
| `systemdPssKb` | {'int': 3569} |
| `tmpfsDevShmKb` | {'int': 3569} |
| `tmpfsOtherKb` | {'int': 3569} |
| `tmpfsRunKb` | {'int': 3569} |
| `tmpfsRunUserKb` | {'int': 3569} |
| `tmpfsTailnetKb` | {'int': 3569} |
| `tmpfsTotalUsedKb` | {'int': 3569} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3569} |
| `boundedLogPssKb` | {'int': 3569} |
| `boxNodeOtherPssKb` | {'int': 3569} |
| `boxSystemPssKb` | {'int': 3569} |
| `cookiePersistPssKb` | {'int': 3569} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3569} |
| `desktopOtherPssKb` | {'int': 3569} |
| `egressTunnelPssKb` | {'int': 3569} |
| `execDaemonPrimaryPssKb` | {'int': 3569} |
| `execDaemonWindowProcesses` | {'int': 3569} |
| `execDaemonWindowPssKb` | {'int': 3569} |
| `exitWatchPssKb` | {'int': 3569} |
| `kind` | {'str': 3569} |
| `memoryTuning` | {'bool': 3569} |
| `memoryWatchPssKb` | {'int': 3569} |
| `picomPssKb` | {'int': 3569} |
| `playwrightServerPssKb` | {'int': 3569} |
| `playwrightWorkerPssKb` | {'int': 3569} |
| `sandHostPssKb` | {'int': 3569} |
| `sessionSyncPssKb` | {'int': 3569} |
| `storeFusePssKb` | {'int': 3569} |
| `supervisorPssKb` | {'int': 3569} |
| `systemdJournaldPssKb` | {'int': 3569} |
| `systemdOtherPssKb` | {'int': 3569} |
| `trustAnchorsPssKb` | {'int': 3569} |
| `uaGovernorPssKb` | {'int': 3569} |
| `unrecognizedNodeProcesses` | {'int': 3569} |
| `unrecognizedNodePssKb` | {'int': 3569} |
| `unrecognizedOtherPssKb` | {'int': 3569} |
| `webBotAuthPssKb` | {'int': 3569} |
| `websockifyPssKb` | {'int': 3569} |
| `windowRouterPssKb` | {'int': 3569} |
| `x11vncPssKb` | {'int': 3569} |
| `xfcePanelPssKb` | {'int': 3569} |
| `xfwm4PssKb` | {'int': 3569} |
| `xvfbPssKb` | {'int': 3569} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 744} |
| `kind` | {'str': 744} |
| `source` | {'str': 744} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3569 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
