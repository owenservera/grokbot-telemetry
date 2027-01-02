# sandbox_telemetry_parse — 2027-01-02 15:08:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7892980 lines=11280
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5091 |
| `process_role_sample` | 5091 |
| `store_fuse_start` | 1086 |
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
| `chromeBrowserPssKb` | {'int': 5091} |
| `chromeGpuPssKb` | {'int': 5091} |
| `chromeOtherPssKb` | {'int': 5091} |
| `chromeProcesses` | {'int': 5091} |
| `chromeProfiles` | {'int': 5091} |
| `chromeRendererMaxPssKb` | {'int': 5091} |
| `chromeRendererPssKb` | {'int': 5091} |
| `chromeRenderers` | {'int': 5091} |
| `chromeTabs` | {'int': 5091} |
| `chromeTabsProbedProfiles` | {'int': 5091} |
| `chromeUtilityPssKb` | {'int': 5091} |
| `desktopPssKb` | {'int': 5091} |
| `hostPssKb` | {'int': 5091} |
| `initMode` | {'str': 5091} |
| `kind` | {'str': 5091} |
| `memAvailableKb` | {'int': 5091} |
| `memTotalKb` | {'int': 5091} |
| `memoryTuning` | {'bool': 5091} |
| `otherPssKb` | {'int': 5091} |
| `processes` | {'int': 5091} |
| `pssFallbackProcesses` | {'int': 5091} |
| `pssShmemKb` | {'int': 5091} |
| `shmemKb` | {'int': 5091} |
| `systemdProcesses` | {'int': 5091} |
| `systemdPssKb` | {'int': 5091} |
| `tmpfsDevShmKb` | {'int': 5091} |
| `tmpfsOtherKb` | {'int': 5091} |
| `tmpfsRunKb` | {'int': 5091} |
| `tmpfsRunUserKb` | {'int': 5091} |
| `tmpfsTailnetKb` | {'int': 5091} |
| `tmpfsTotalUsedKb` | {'int': 5091} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5091} |
| `boundedLogPssKb` | {'int': 5091} |
| `boxNodeOtherPssKb` | {'int': 5091} |
| `boxSystemPssKb` | {'int': 5091} |
| `cookiePersistPssKb` | {'int': 5091} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5091} |
| `desktopOtherPssKb` | {'int': 5091} |
| `egressTunnelPssKb` | {'int': 5091} |
| `execDaemonPrimaryPssKb` | {'int': 5091} |
| `execDaemonWindowProcesses` | {'int': 5091} |
| `execDaemonWindowPssKb` | {'int': 5091} |
| `exitWatchPssKb` | {'int': 5091} |
| `kind` | {'str': 5091} |
| `memoryTuning` | {'bool': 5091} |
| `memoryWatchPssKb` | {'int': 5091} |
| `picomPssKb` | {'int': 5091} |
| `playwrightServerPssKb` | {'int': 5091} |
| `playwrightWorkerPssKb` | {'int': 5091} |
| `sandHostPssKb` | {'int': 5091} |
| `sessionSyncPssKb` | {'int': 5091} |
| `storeFusePssKb` | {'int': 5091} |
| `supervisorPssKb` | {'int': 5091} |
| `systemdJournaldPssKb` | {'int': 5091} |
| `systemdOtherPssKb` | {'int': 5091} |
| `trustAnchorsPssKb` | {'int': 5091} |
| `uaGovernorPssKb` | {'int': 5091} |
| `unrecognizedNodeProcesses` | {'int': 5091} |
| `unrecognizedNodePssKb` | {'int': 5091} |
| `unrecognizedOtherPssKb` | {'int': 5091} |
| `webBotAuthPssKb` | {'int': 5091} |
| `websockifyPssKb` | {'int': 5091} |
| `windowRouterPssKb` | {'int': 5091} |
| `x11vncPssKb` | {'int': 5091} |
| `xfcePanelPssKb` | {'int': 5091} |
| `xfwm4PssKb` | {'int': 5091} |
| `xvfbPssKb` | {'int': 5091} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1086} |
| `kind` | {'str': 1086} |
| `source` | {'str': 1086} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5091 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
