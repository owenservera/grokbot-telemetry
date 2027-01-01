# sandbox_telemetry_parse — 2027-01-01 21:14:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6743973 lines=9638
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4350 |
| `process_role_sample` | 4350 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4350} |
| `chromeGpuPssKb` | {'int': 4350} |
| `chromeOtherPssKb` | {'int': 4350} |
| `chromeProcesses` | {'int': 4350} |
| `chromeProfiles` | {'int': 4350} |
| `chromeRendererMaxPssKb` | {'int': 4350} |
| `chromeRendererPssKb` | {'int': 4350} |
| `chromeRenderers` | {'int': 4350} |
| `chromeTabs` | {'int': 4350} |
| `chromeTabsProbedProfiles` | {'int': 4350} |
| `chromeUtilityPssKb` | {'int': 4350} |
| `desktopPssKb` | {'int': 4350} |
| `hostPssKb` | {'int': 4350} |
| `initMode` | {'str': 4350} |
| `kind` | {'str': 4350} |
| `memAvailableKb` | {'int': 4350} |
| `memTotalKb` | {'int': 4350} |
| `memoryTuning` | {'bool': 4350} |
| `otherPssKb` | {'int': 4350} |
| `processes` | {'int': 4350} |
| `pssFallbackProcesses` | {'int': 4350} |
| `pssShmemKb` | {'int': 4350} |
| `shmemKb` | {'int': 4350} |
| `systemdProcesses` | {'int': 4350} |
| `systemdPssKb` | {'int': 4350} |
| `tmpfsDevShmKb` | {'int': 4350} |
| `tmpfsOtherKb` | {'int': 4350} |
| `tmpfsRunKb` | {'int': 4350} |
| `tmpfsRunUserKb` | {'int': 4350} |
| `tmpfsTailnetKb` | {'int': 4350} |
| `tmpfsTotalUsedKb` | {'int': 4350} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4350} |
| `boundedLogPssKb` | {'int': 4350} |
| `boxNodeOtherPssKb` | {'int': 4350} |
| `boxSystemPssKb` | {'int': 4350} |
| `cookiePersistPssKb` | {'int': 4350} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4350} |
| `desktopOtherPssKb` | {'int': 4350} |
| `egressTunnelPssKb` | {'int': 4350} |
| `execDaemonPrimaryPssKb` | {'int': 4350} |
| `execDaemonWindowProcesses` | {'int': 4350} |
| `execDaemonWindowPssKb` | {'int': 4350} |
| `exitWatchPssKb` | {'int': 4350} |
| `kind` | {'str': 4350} |
| `memoryTuning` | {'bool': 4350} |
| `memoryWatchPssKb` | {'int': 4350} |
| `picomPssKb` | {'int': 4350} |
| `playwrightServerPssKb` | {'int': 4350} |
| `playwrightWorkerPssKb` | {'int': 4350} |
| `sandHostPssKb` | {'int': 4350} |
| `sessionSyncPssKb` | {'int': 4350} |
| `storeFusePssKb` | {'int': 4350} |
| `supervisorPssKb` | {'int': 4350} |
| `systemdJournaldPssKb` | {'int': 4350} |
| `systemdOtherPssKb` | {'int': 4350} |
| `trustAnchorsPssKb` | {'int': 4350} |
| `uaGovernorPssKb` | {'int': 4350} |
| `unrecognizedNodeProcesses` | {'int': 4350} |
| `unrecognizedNodePssKb` | {'int': 4350} |
| `unrecognizedOtherPssKb` | {'int': 4350} |
| `webBotAuthPssKb` | {'int': 4350} |
| `websockifyPssKb` | {'int': 4350} |
| `windowRouterPssKb` | {'int': 4350} |
| `x11vncPssKb` | {'int': 4350} |
| `xfcePanelPssKb` | {'int': 4350} |
| `xfwm4PssKb` | {'int': 4350} |
| `xvfbPssKb` | {'int': 4350} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4350 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
