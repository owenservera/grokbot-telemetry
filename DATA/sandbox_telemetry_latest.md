# sandbox_telemetry_parse — 2027-01-02 03:18:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7134487 lines=10194
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4602 |
| `process_role_sample` | 4602 |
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
| `chromeBrowserPssKb` | {'int': 4602} |
| `chromeGpuPssKb` | {'int': 4602} |
| `chromeOtherPssKb` | {'int': 4602} |
| `chromeProcesses` | {'int': 4602} |
| `chromeProfiles` | {'int': 4602} |
| `chromeRendererMaxPssKb` | {'int': 4602} |
| `chromeRendererPssKb` | {'int': 4602} |
| `chromeRenderers` | {'int': 4602} |
| `chromeTabs` | {'int': 4602} |
| `chromeTabsProbedProfiles` | {'int': 4602} |
| `chromeUtilityPssKb` | {'int': 4602} |
| `desktopPssKb` | {'int': 4602} |
| `hostPssKb` | {'int': 4602} |
| `initMode` | {'str': 4602} |
| `kind` | {'str': 4602} |
| `memAvailableKb` | {'int': 4602} |
| `memTotalKb` | {'int': 4602} |
| `memoryTuning` | {'bool': 4602} |
| `otherPssKb` | {'int': 4602} |
| `processes` | {'int': 4602} |
| `pssFallbackProcesses` | {'int': 4602} |
| `pssShmemKb` | {'int': 4602} |
| `shmemKb` | {'int': 4602} |
| `systemdProcesses` | {'int': 4602} |
| `systemdPssKb` | {'int': 4602} |
| `tmpfsDevShmKb` | {'int': 4602} |
| `tmpfsOtherKb` | {'int': 4602} |
| `tmpfsRunKb` | {'int': 4602} |
| `tmpfsRunUserKb` | {'int': 4602} |
| `tmpfsTailnetKb` | {'int': 4602} |
| `tmpfsTotalUsedKb` | {'int': 4602} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4602} |
| `boundedLogPssKb` | {'int': 4602} |
| `boxNodeOtherPssKb` | {'int': 4602} |
| `boxSystemPssKb` | {'int': 4602} |
| `cookiePersistPssKb` | {'int': 4602} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4602} |
| `desktopOtherPssKb` | {'int': 4602} |
| `egressTunnelPssKb` | {'int': 4602} |
| `execDaemonPrimaryPssKb` | {'int': 4602} |
| `execDaemonWindowProcesses` | {'int': 4602} |
| `execDaemonWindowPssKb` | {'int': 4602} |
| `exitWatchPssKb` | {'int': 4602} |
| `kind` | {'str': 4602} |
| `memoryTuning` | {'bool': 4602} |
| `memoryWatchPssKb` | {'int': 4602} |
| `picomPssKb` | {'int': 4602} |
| `playwrightServerPssKb` | {'int': 4602} |
| `playwrightWorkerPssKb` | {'int': 4602} |
| `sandHostPssKb` | {'int': 4602} |
| `sessionSyncPssKb` | {'int': 4602} |
| `storeFusePssKb` | {'int': 4602} |
| `supervisorPssKb` | {'int': 4602} |
| `systemdJournaldPssKb` | {'int': 4602} |
| `systemdOtherPssKb` | {'int': 4602} |
| `trustAnchorsPssKb` | {'int': 4602} |
| `uaGovernorPssKb` | {'int': 4602} |
| `unrecognizedNodeProcesses` | {'int': 4602} |
| `unrecognizedNodePssKb` | {'int': 4602} |
| `unrecognizedOtherPssKb` | {'int': 4602} |
| `webBotAuthPssKb` | {'int': 4602} |
| `websockifyPssKb` | {'int': 4602} |
| `windowRouterPssKb` | {'int': 4602} |
| `x11vncPssKb` | {'int': 4602} |
| `xfcePanelPssKb` | {'int': 4602} |
| `xfwm4PssKb` | {'int': 4602} |
| `xvfbPssKb` | {'int': 4602} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 978} |
| `kind` | {'str': 978} |
| `source` | {'str': 978} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4602 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
