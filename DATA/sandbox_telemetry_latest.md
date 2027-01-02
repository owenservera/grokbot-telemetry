# sandbox_telemetry_parse — 2027-01-02 13:54:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7826152 lines=11183
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5048 |
| `process_role_sample` | 5048 |
| `store_fuse_start` | 1075 |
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
| `chromeBrowserPssKb` | {'int': 5048} |
| `chromeGpuPssKb` | {'int': 5048} |
| `chromeOtherPssKb` | {'int': 5048} |
| `chromeProcesses` | {'int': 5048} |
| `chromeProfiles` | {'int': 5048} |
| `chromeRendererMaxPssKb` | {'int': 5048} |
| `chromeRendererPssKb` | {'int': 5048} |
| `chromeRenderers` | {'int': 5048} |
| `chromeTabs` | {'int': 5048} |
| `chromeTabsProbedProfiles` | {'int': 5048} |
| `chromeUtilityPssKb` | {'int': 5048} |
| `desktopPssKb` | {'int': 5048} |
| `hostPssKb` | {'int': 5048} |
| `initMode` | {'str': 5048} |
| `kind` | {'str': 5048} |
| `memAvailableKb` | {'int': 5048} |
| `memTotalKb` | {'int': 5048} |
| `memoryTuning` | {'bool': 5048} |
| `otherPssKb` | {'int': 5048} |
| `processes` | {'int': 5048} |
| `pssFallbackProcesses` | {'int': 5048} |
| `pssShmemKb` | {'int': 5048} |
| `shmemKb` | {'int': 5048} |
| `systemdProcesses` | {'int': 5048} |
| `systemdPssKb` | {'int': 5048} |
| `tmpfsDevShmKb` | {'int': 5048} |
| `tmpfsOtherKb` | {'int': 5048} |
| `tmpfsRunKb` | {'int': 5048} |
| `tmpfsRunUserKb` | {'int': 5048} |
| `tmpfsTailnetKb` | {'int': 5048} |
| `tmpfsTotalUsedKb` | {'int': 5048} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5048} |
| `boundedLogPssKb` | {'int': 5048} |
| `boxNodeOtherPssKb` | {'int': 5048} |
| `boxSystemPssKb` | {'int': 5048} |
| `cookiePersistPssKb` | {'int': 5048} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5048} |
| `desktopOtherPssKb` | {'int': 5048} |
| `egressTunnelPssKb` | {'int': 5048} |
| `execDaemonPrimaryPssKb` | {'int': 5048} |
| `execDaemonWindowProcesses` | {'int': 5048} |
| `execDaemonWindowPssKb` | {'int': 5048} |
| `exitWatchPssKb` | {'int': 5048} |
| `kind` | {'str': 5048} |
| `memoryTuning` | {'bool': 5048} |
| `memoryWatchPssKb` | {'int': 5048} |
| `picomPssKb` | {'int': 5048} |
| `playwrightServerPssKb` | {'int': 5048} |
| `playwrightWorkerPssKb` | {'int': 5048} |
| `sandHostPssKb` | {'int': 5048} |
| `sessionSyncPssKb` | {'int': 5048} |
| `storeFusePssKb` | {'int': 5048} |
| `supervisorPssKb` | {'int': 5048} |
| `systemdJournaldPssKb` | {'int': 5048} |
| `systemdOtherPssKb` | {'int': 5048} |
| `trustAnchorsPssKb` | {'int': 5048} |
| `uaGovernorPssKb` | {'int': 5048} |
| `unrecognizedNodeProcesses` | {'int': 5048} |
| `unrecognizedNodePssKb` | {'int': 5048} |
| `unrecognizedOtherPssKb` | {'int': 5048} |
| `webBotAuthPssKb` | {'int': 5048} |
| `websockifyPssKb` | {'int': 5048} |
| `windowRouterPssKb` | {'int': 5048} |
| `x11vncPssKb` | {'int': 5048} |
| `xfcePanelPssKb` | {'int': 5048} |
| `xfwm4PssKb` | {'int': 5048} |
| `xvfbPssKb` | {'int': 5048} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1075} |
| `kind` | {'str': 1075} |
| `source` | {'str': 1075} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5048 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
