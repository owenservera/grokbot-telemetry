# sandbox_telemetry_parse — 2027-01-02 17:42:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8092352 lines=11556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5220 |
| `process_role_sample` | 5220 |
| `store_fuse_start` | 1102 |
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
| `chromeBrowserPssKb` | {'int': 5220} |
| `chromeGpuPssKb` | {'int': 5220} |
| `chromeOtherPssKb` | {'int': 5220} |
| `chromeProcesses` | {'int': 5220} |
| `chromeProfiles` | {'int': 5220} |
| `chromeRendererMaxPssKb` | {'int': 5220} |
| `chromeRendererPssKb` | {'int': 5220} |
| `chromeRenderers` | {'int': 5220} |
| `chromeTabs` | {'int': 5220} |
| `chromeTabsProbedProfiles` | {'int': 5220} |
| `chromeUtilityPssKb` | {'int': 5220} |
| `desktopPssKb` | {'int': 5220} |
| `hostPssKb` | {'int': 5220} |
| `initMode` | {'str': 5220} |
| `kind` | {'str': 5220} |
| `memAvailableKb` | {'int': 5220} |
| `memTotalKb` | {'int': 5220} |
| `memoryTuning` | {'bool': 5220} |
| `otherPssKb` | {'int': 5220} |
| `processes` | {'int': 5220} |
| `pssFallbackProcesses` | {'int': 5220} |
| `pssShmemKb` | {'int': 5220} |
| `shmemKb` | {'int': 5220} |
| `systemdProcesses` | {'int': 5220} |
| `systemdPssKb` | {'int': 5220} |
| `tmpfsDevShmKb` | {'int': 5220} |
| `tmpfsOtherKb` | {'int': 5220} |
| `tmpfsRunKb` | {'int': 5220} |
| `tmpfsRunUserKb` | {'int': 5220} |
| `tmpfsTailnetKb` | {'int': 5220} |
| `tmpfsTotalUsedKb` | {'int': 5220} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5220} |
| `boundedLogPssKb` | {'int': 5220} |
| `boxNodeOtherPssKb` | {'int': 5220} |
| `boxSystemPssKb` | {'int': 5220} |
| `cookiePersistPssKb` | {'int': 5220} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5220} |
| `desktopOtherPssKb` | {'int': 5220} |
| `egressTunnelPssKb` | {'int': 5220} |
| `execDaemonPrimaryPssKb` | {'int': 5220} |
| `execDaemonWindowProcesses` | {'int': 5220} |
| `execDaemonWindowPssKb` | {'int': 5220} |
| `exitWatchPssKb` | {'int': 5220} |
| `kind` | {'str': 5220} |
| `memoryTuning` | {'bool': 5220} |
| `memoryWatchPssKb` | {'int': 5220} |
| `picomPssKb` | {'int': 5220} |
| `playwrightServerPssKb` | {'int': 5220} |
| `playwrightWorkerPssKb` | {'int': 5220} |
| `sandHostPssKb` | {'int': 5220} |
| `sessionSyncPssKb` | {'int': 5220} |
| `storeFusePssKb` | {'int': 5220} |
| `supervisorPssKb` | {'int': 5220} |
| `systemdJournaldPssKb` | {'int': 5220} |
| `systemdOtherPssKb` | {'int': 5220} |
| `trustAnchorsPssKb` | {'int': 5220} |
| `uaGovernorPssKb` | {'int': 5220} |
| `unrecognizedNodeProcesses` | {'int': 5220} |
| `unrecognizedNodePssKb` | {'int': 5220} |
| `unrecognizedOtherPssKb` | {'int': 5220} |
| `webBotAuthPssKb` | {'int': 5220} |
| `websockifyPssKb` | {'int': 5220} |
| `windowRouterPssKb` | {'int': 5220} |
| `x11vncPssKb` | {'int': 5220} |
| `xfcePanelPssKb` | {'int': 5220} |
| `xfwm4PssKb` | {'int': 5220} |
| `xvfbPssKb` | {'int': 5220} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1102} |
| `kind` | {'str': 1102} |
| `source` | {'str': 1102} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5220 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
