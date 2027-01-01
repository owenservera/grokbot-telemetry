# sandbox_telemetry_parse — 2027-01-01 02:08:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5513466 lines=7866
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3557 |
| `process_role_sample` | 3557 |
| `store_fuse_start` | 740 |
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
| `chromeBrowserPssKb` | {'int': 3557} |
| `chromeGpuPssKb` | {'int': 3557} |
| `chromeOtherPssKb` | {'int': 3557} |
| `chromeProcesses` | {'int': 3557} |
| `chromeProfiles` | {'int': 3557} |
| `chromeRendererMaxPssKb` | {'int': 3557} |
| `chromeRendererPssKb` | {'int': 3557} |
| `chromeRenderers` | {'int': 3557} |
| `chromeTabs` | {'int': 3557} |
| `chromeTabsProbedProfiles` | {'int': 3557} |
| `chromeUtilityPssKb` | {'int': 3557} |
| `desktopPssKb` | {'int': 3557} |
| `hostPssKb` | {'int': 3557} |
| `initMode` | {'str': 3557} |
| `kind` | {'str': 3557} |
| `memAvailableKb` | {'int': 3557} |
| `memTotalKb` | {'int': 3557} |
| `memoryTuning` | {'bool': 3557} |
| `otherPssKb` | {'int': 3557} |
| `processes` | {'int': 3557} |
| `pssFallbackProcesses` | {'int': 3557} |
| `pssShmemKb` | {'int': 3557} |
| `shmemKb` | {'int': 3557} |
| `systemdProcesses` | {'int': 3557} |
| `systemdPssKb` | {'int': 3557} |
| `tmpfsDevShmKb` | {'int': 3557} |
| `tmpfsOtherKb` | {'int': 3557} |
| `tmpfsRunKb` | {'int': 3557} |
| `tmpfsRunUserKb` | {'int': 3557} |
| `tmpfsTailnetKb` | {'int': 3557} |
| `tmpfsTotalUsedKb` | {'int': 3557} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3557} |
| `boundedLogPssKb` | {'int': 3557} |
| `boxNodeOtherPssKb` | {'int': 3557} |
| `boxSystemPssKb` | {'int': 3557} |
| `cookiePersistPssKb` | {'int': 3557} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3557} |
| `desktopOtherPssKb` | {'int': 3557} |
| `egressTunnelPssKb` | {'int': 3557} |
| `execDaemonPrimaryPssKb` | {'int': 3557} |
| `execDaemonWindowProcesses` | {'int': 3557} |
| `execDaemonWindowPssKb` | {'int': 3557} |
| `exitWatchPssKb` | {'int': 3557} |
| `kind` | {'str': 3557} |
| `memoryTuning` | {'bool': 3557} |
| `memoryWatchPssKb` | {'int': 3557} |
| `picomPssKb` | {'int': 3557} |
| `playwrightServerPssKb` | {'int': 3557} |
| `playwrightWorkerPssKb` | {'int': 3557} |
| `sandHostPssKb` | {'int': 3557} |
| `sessionSyncPssKb` | {'int': 3557} |
| `storeFusePssKb` | {'int': 3557} |
| `supervisorPssKb` | {'int': 3557} |
| `systemdJournaldPssKb` | {'int': 3557} |
| `systemdOtherPssKb` | {'int': 3557} |
| `trustAnchorsPssKb` | {'int': 3557} |
| `uaGovernorPssKb` | {'int': 3557} |
| `unrecognizedNodeProcesses` | {'int': 3557} |
| `unrecognizedNodePssKb` | {'int': 3557} |
| `unrecognizedOtherPssKb` | {'int': 3557} |
| `webBotAuthPssKb` | {'int': 3557} |
| `websockifyPssKb` | {'int': 3557} |
| `windowRouterPssKb` | {'int': 3557} |
| `x11vncPssKb` | {'int': 3557} |
| `xfcePanelPssKb` | {'int': 3557} |
| `xfwm4PssKb` | {'int': 3557} |
| `xvfbPssKb` | {'int': 3557} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 740} |
| `kind` | {'str': 740} |
| `source` | {'str': 740} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3557 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
