# sandbox_telemetry_parse — 2027-01-02 14:03:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7830831 lines=11190
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5051 |
| `process_role_sample` | 5051 |
| `store_fuse_start` | 1076 |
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
| `chromeBrowserPssKb` | {'int': 5051} |
| `chromeGpuPssKb` | {'int': 5051} |
| `chromeOtherPssKb` | {'int': 5051} |
| `chromeProcesses` | {'int': 5051} |
| `chromeProfiles` | {'int': 5051} |
| `chromeRendererMaxPssKb` | {'int': 5051} |
| `chromeRendererPssKb` | {'int': 5051} |
| `chromeRenderers` | {'int': 5051} |
| `chromeTabs` | {'int': 5051} |
| `chromeTabsProbedProfiles` | {'int': 5051} |
| `chromeUtilityPssKb` | {'int': 5051} |
| `desktopPssKb` | {'int': 5051} |
| `hostPssKb` | {'int': 5051} |
| `initMode` | {'str': 5051} |
| `kind` | {'str': 5051} |
| `memAvailableKb` | {'int': 5051} |
| `memTotalKb` | {'int': 5051} |
| `memoryTuning` | {'bool': 5051} |
| `otherPssKb` | {'int': 5051} |
| `processes` | {'int': 5051} |
| `pssFallbackProcesses` | {'int': 5051} |
| `pssShmemKb` | {'int': 5051} |
| `shmemKb` | {'int': 5051} |
| `systemdProcesses` | {'int': 5051} |
| `systemdPssKb` | {'int': 5051} |
| `tmpfsDevShmKb` | {'int': 5051} |
| `tmpfsOtherKb` | {'int': 5051} |
| `tmpfsRunKb` | {'int': 5051} |
| `tmpfsRunUserKb` | {'int': 5051} |
| `tmpfsTailnetKb` | {'int': 5051} |
| `tmpfsTotalUsedKb` | {'int': 5051} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5051} |
| `boundedLogPssKb` | {'int': 5051} |
| `boxNodeOtherPssKb` | {'int': 5051} |
| `boxSystemPssKb` | {'int': 5051} |
| `cookiePersistPssKb` | {'int': 5051} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5051} |
| `desktopOtherPssKb` | {'int': 5051} |
| `egressTunnelPssKb` | {'int': 5051} |
| `execDaemonPrimaryPssKb` | {'int': 5051} |
| `execDaemonWindowProcesses` | {'int': 5051} |
| `execDaemonWindowPssKb` | {'int': 5051} |
| `exitWatchPssKb` | {'int': 5051} |
| `kind` | {'str': 5051} |
| `memoryTuning` | {'bool': 5051} |
| `memoryWatchPssKb` | {'int': 5051} |
| `picomPssKb` | {'int': 5051} |
| `playwrightServerPssKb` | {'int': 5051} |
| `playwrightWorkerPssKb` | {'int': 5051} |
| `sandHostPssKb` | {'int': 5051} |
| `sessionSyncPssKb` | {'int': 5051} |
| `storeFusePssKb` | {'int': 5051} |
| `supervisorPssKb` | {'int': 5051} |
| `systemdJournaldPssKb` | {'int': 5051} |
| `systemdOtherPssKb` | {'int': 5051} |
| `trustAnchorsPssKb` | {'int': 5051} |
| `uaGovernorPssKb` | {'int': 5051} |
| `unrecognizedNodeProcesses` | {'int': 5051} |
| `unrecognizedNodePssKb` | {'int': 5051} |
| `unrecognizedOtherPssKb` | {'int': 5051} |
| `webBotAuthPssKb` | {'int': 5051} |
| `websockifyPssKb` | {'int': 5051} |
| `windowRouterPssKb` | {'int': 5051} |
| `x11vncPssKb` | {'int': 5051} |
| `xfcePanelPssKb` | {'int': 5051} |
| `xfwm4PssKb` | {'int': 5051} |
| `xvfbPssKb` | {'int': 5051} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1076} |
| `kind` | {'str': 1076} |
| `source` | {'str': 1076} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5051 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
