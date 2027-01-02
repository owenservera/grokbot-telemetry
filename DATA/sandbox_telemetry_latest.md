# sandbox_telemetry_parse — 2027-01-02 17:24:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8067652 lines=11522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5204 |
| `process_role_sample` | 5204 |
| `store_fuse_start` | 1100 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5204} |
| `chromeGpuPssKb` | {'int': 5204} |
| `chromeOtherPssKb` | {'int': 5204} |
| `chromeProcesses` | {'int': 5204} |
| `chromeProfiles` | {'int': 5204} |
| `chromeRendererMaxPssKb` | {'int': 5204} |
| `chromeRendererPssKb` | {'int': 5204} |
| `chromeRenderers` | {'int': 5204} |
| `chromeTabs` | {'int': 5204} |
| `chromeTabsProbedProfiles` | {'int': 5204} |
| `chromeUtilityPssKb` | {'int': 5204} |
| `desktopPssKb` | {'int': 5204} |
| `hostPssKb` | {'int': 5204} |
| `initMode` | {'str': 5204} |
| `kind` | {'str': 5204} |
| `memAvailableKb` | {'int': 5204} |
| `memTotalKb` | {'int': 5204} |
| `memoryTuning` | {'bool': 5204} |
| `otherPssKb` | {'int': 5204} |
| `processes` | {'int': 5204} |
| `pssFallbackProcesses` | {'int': 5204} |
| `pssShmemKb` | {'int': 5204} |
| `shmemKb` | {'int': 5204} |
| `systemdProcesses` | {'int': 5204} |
| `systemdPssKb` | {'int': 5204} |
| `tmpfsDevShmKb` | {'int': 5204} |
| `tmpfsOtherKb` | {'int': 5204} |
| `tmpfsRunKb` | {'int': 5204} |
| `tmpfsRunUserKb` | {'int': 5204} |
| `tmpfsTailnetKb` | {'int': 5204} |
| `tmpfsTotalUsedKb` | {'int': 5204} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5204} |
| `boundedLogPssKb` | {'int': 5204} |
| `boxNodeOtherPssKb` | {'int': 5204} |
| `boxSystemPssKb` | {'int': 5204} |
| `cookiePersistPssKb` | {'int': 5204} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5204} |
| `desktopOtherPssKb` | {'int': 5204} |
| `egressTunnelPssKb` | {'int': 5204} |
| `execDaemonPrimaryPssKb` | {'int': 5204} |
| `execDaemonWindowProcesses` | {'int': 5204} |
| `execDaemonWindowPssKb` | {'int': 5204} |
| `exitWatchPssKb` | {'int': 5204} |
| `kind` | {'str': 5204} |
| `memoryTuning` | {'bool': 5204} |
| `memoryWatchPssKb` | {'int': 5204} |
| `picomPssKb` | {'int': 5204} |
| `playwrightServerPssKb` | {'int': 5204} |
| `playwrightWorkerPssKb` | {'int': 5204} |
| `sandHostPssKb` | {'int': 5204} |
| `sessionSyncPssKb` | {'int': 5204} |
| `storeFusePssKb` | {'int': 5204} |
| `supervisorPssKb` | {'int': 5204} |
| `systemdJournaldPssKb` | {'int': 5204} |
| `systemdOtherPssKb` | {'int': 5204} |
| `trustAnchorsPssKb` | {'int': 5204} |
| `uaGovernorPssKb` | {'int': 5204} |
| `unrecognizedNodeProcesses` | {'int': 5204} |
| `unrecognizedNodePssKb` | {'int': 5204} |
| `unrecognizedOtherPssKb` | {'int': 5204} |
| `webBotAuthPssKb` | {'int': 5204} |
| `websockifyPssKb` | {'int': 5204} |
| `windowRouterPssKb` | {'int': 5204} |
| `x11vncPssKb` | {'int': 5204} |
| `xfcePanelPssKb` | {'int': 5204} |
| `xfwm4PssKb` | {'int': 5204} |
| `xvfbPssKb` | {'int': 5204} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1100} |
| `kind` | {'str': 1100} |
| `source` | {'str': 1100} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5204 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
