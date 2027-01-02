# sandbox_telemetry_parse — 2027-01-02 14:17:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7844868 lines=11211
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5060 |
| `process_role_sample` | 5060 |
| `store_fuse_start` | 1079 |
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
| `chromeBrowserPssKb` | {'int': 5060} |
| `chromeGpuPssKb` | {'int': 5060} |
| `chromeOtherPssKb` | {'int': 5060} |
| `chromeProcesses` | {'int': 5060} |
| `chromeProfiles` | {'int': 5060} |
| `chromeRendererMaxPssKb` | {'int': 5060} |
| `chromeRendererPssKb` | {'int': 5060} |
| `chromeRenderers` | {'int': 5060} |
| `chromeTabs` | {'int': 5060} |
| `chromeTabsProbedProfiles` | {'int': 5060} |
| `chromeUtilityPssKb` | {'int': 5060} |
| `desktopPssKb` | {'int': 5060} |
| `hostPssKb` | {'int': 5060} |
| `initMode` | {'str': 5060} |
| `kind` | {'str': 5060} |
| `memAvailableKb` | {'int': 5060} |
| `memTotalKb` | {'int': 5060} |
| `memoryTuning` | {'bool': 5060} |
| `otherPssKb` | {'int': 5060} |
| `processes` | {'int': 5060} |
| `pssFallbackProcesses` | {'int': 5060} |
| `pssShmemKb` | {'int': 5060} |
| `shmemKb` | {'int': 5060} |
| `systemdProcesses` | {'int': 5060} |
| `systemdPssKb` | {'int': 5060} |
| `tmpfsDevShmKb` | {'int': 5060} |
| `tmpfsOtherKb` | {'int': 5060} |
| `tmpfsRunKb` | {'int': 5060} |
| `tmpfsRunUserKb` | {'int': 5060} |
| `tmpfsTailnetKb` | {'int': 5060} |
| `tmpfsTotalUsedKb` | {'int': 5060} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5060} |
| `boundedLogPssKb` | {'int': 5060} |
| `boxNodeOtherPssKb` | {'int': 5060} |
| `boxSystemPssKb` | {'int': 5060} |
| `cookiePersistPssKb` | {'int': 5060} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5060} |
| `desktopOtherPssKb` | {'int': 5060} |
| `egressTunnelPssKb` | {'int': 5060} |
| `execDaemonPrimaryPssKb` | {'int': 5060} |
| `execDaemonWindowProcesses` | {'int': 5060} |
| `execDaemonWindowPssKb` | {'int': 5060} |
| `exitWatchPssKb` | {'int': 5060} |
| `kind` | {'str': 5060} |
| `memoryTuning` | {'bool': 5060} |
| `memoryWatchPssKb` | {'int': 5060} |
| `picomPssKb` | {'int': 5060} |
| `playwrightServerPssKb` | {'int': 5060} |
| `playwrightWorkerPssKb` | {'int': 5060} |
| `sandHostPssKb` | {'int': 5060} |
| `sessionSyncPssKb` | {'int': 5060} |
| `storeFusePssKb` | {'int': 5060} |
| `supervisorPssKb` | {'int': 5060} |
| `systemdJournaldPssKb` | {'int': 5060} |
| `systemdOtherPssKb` | {'int': 5060} |
| `trustAnchorsPssKb` | {'int': 5060} |
| `uaGovernorPssKb` | {'int': 5060} |
| `unrecognizedNodeProcesses` | {'int': 5060} |
| `unrecognizedNodePssKb` | {'int': 5060} |
| `unrecognizedOtherPssKb` | {'int': 5060} |
| `webBotAuthPssKb` | {'int': 5060} |
| `websockifyPssKb` | {'int': 5060} |
| `windowRouterPssKb` | {'int': 5060} |
| `x11vncPssKb` | {'int': 5060} |
| `xfcePanelPssKb` | {'int': 5060} |
| `xfwm4PssKb` | {'int': 5060} |
| `xvfbPssKb` | {'int': 5060} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1079} |
| `kind` | {'str': 1079} |
| `source` | {'str': 1079} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5060 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
