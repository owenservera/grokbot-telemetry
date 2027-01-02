# sandbox_telemetry_parse — 2027-01-02 13:43:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7813656 lines=11164
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5040 |
| `process_role_sample` | 5040 |
| `store_fuse_start` | 1072 |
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
| `chromeBrowserPssKb` | {'int': 5040} |
| `chromeGpuPssKb` | {'int': 5040} |
| `chromeOtherPssKb` | {'int': 5040} |
| `chromeProcesses` | {'int': 5040} |
| `chromeProfiles` | {'int': 5040} |
| `chromeRendererMaxPssKb` | {'int': 5040} |
| `chromeRendererPssKb` | {'int': 5040} |
| `chromeRenderers` | {'int': 5040} |
| `chromeTabs` | {'int': 5040} |
| `chromeTabsProbedProfiles` | {'int': 5040} |
| `chromeUtilityPssKb` | {'int': 5040} |
| `desktopPssKb` | {'int': 5040} |
| `hostPssKb` | {'int': 5040} |
| `initMode` | {'str': 5040} |
| `kind` | {'str': 5040} |
| `memAvailableKb` | {'int': 5040} |
| `memTotalKb` | {'int': 5040} |
| `memoryTuning` | {'bool': 5040} |
| `otherPssKb` | {'int': 5040} |
| `processes` | {'int': 5040} |
| `pssFallbackProcesses` | {'int': 5040} |
| `pssShmemKb` | {'int': 5040} |
| `shmemKb` | {'int': 5040} |
| `systemdProcesses` | {'int': 5040} |
| `systemdPssKb` | {'int': 5040} |
| `tmpfsDevShmKb` | {'int': 5040} |
| `tmpfsOtherKb` | {'int': 5040} |
| `tmpfsRunKb` | {'int': 5040} |
| `tmpfsRunUserKb` | {'int': 5040} |
| `tmpfsTailnetKb` | {'int': 5040} |
| `tmpfsTotalUsedKb` | {'int': 5040} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5040} |
| `boundedLogPssKb` | {'int': 5040} |
| `boxNodeOtherPssKb` | {'int': 5040} |
| `boxSystemPssKb` | {'int': 5040} |
| `cookiePersistPssKb` | {'int': 5040} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5040} |
| `desktopOtherPssKb` | {'int': 5040} |
| `egressTunnelPssKb` | {'int': 5040} |
| `execDaemonPrimaryPssKb` | {'int': 5040} |
| `execDaemonWindowProcesses` | {'int': 5040} |
| `execDaemonWindowPssKb` | {'int': 5040} |
| `exitWatchPssKb` | {'int': 5040} |
| `kind` | {'str': 5040} |
| `memoryTuning` | {'bool': 5040} |
| `memoryWatchPssKb` | {'int': 5040} |
| `picomPssKb` | {'int': 5040} |
| `playwrightServerPssKb` | {'int': 5040} |
| `playwrightWorkerPssKb` | {'int': 5040} |
| `sandHostPssKb` | {'int': 5040} |
| `sessionSyncPssKb` | {'int': 5040} |
| `storeFusePssKb` | {'int': 5040} |
| `supervisorPssKb` | {'int': 5040} |
| `systemdJournaldPssKb` | {'int': 5040} |
| `systemdOtherPssKb` | {'int': 5040} |
| `trustAnchorsPssKb` | {'int': 5040} |
| `uaGovernorPssKb` | {'int': 5040} |
| `unrecognizedNodeProcesses` | {'int': 5040} |
| `unrecognizedNodePssKb` | {'int': 5040} |
| `unrecognizedOtherPssKb` | {'int': 5040} |
| `webBotAuthPssKb` | {'int': 5040} |
| `websockifyPssKb` | {'int': 5040} |
| `windowRouterPssKb` | {'int': 5040} |
| `x11vncPssKb` | {'int': 5040} |
| `xfcePanelPssKb` | {'int': 5040} |
| `xfwm4PssKb` | {'int': 5040} |
| `xvfbPssKb` | {'int': 5040} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1072} |
| `kind` | {'str': 1072} |
| `source` | {'str': 1072} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5040 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
