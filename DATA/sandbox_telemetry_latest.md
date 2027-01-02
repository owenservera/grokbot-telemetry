# sandbox_telemetry_parse — 2027-01-02 16:55:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8039556 lines=11480
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5186 |
| `process_role_sample` | 5186 |
| `store_fuse_start` | 1094 |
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
| `chromeBrowserPssKb` | {'int': 5186} |
| `chromeGpuPssKb` | {'int': 5186} |
| `chromeOtherPssKb` | {'int': 5186} |
| `chromeProcesses` | {'int': 5186} |
| `chromeProfiles` | {'int': 5186} |
| `chromeRendererMaxPssKb` | {'int': 5186} |
| `chromeRendererPssKb` | {'int': 5186} |
| `chromeRenderers` | {'int': 5186} |
| `chromeTabs` | {'int': 5186} |
| `chromeTabsProbedProfiles` | {'int': 5186} |
| `chromeUtilityPssKb` | {'int': 5186} |
| `desktopPssKb` | {'int': 5186} |
| `hostPssKb` | {'int': 5186} |
| `initMode` | {'str': 5186} |
| `kind` | {'str': 5186} |
| `memAvailableKb` | {'int': 5186} |
| `memTotalKb` | {'int': 5186} |
| `memoryTuning` | {'bool': 5186} |
| `otherPssKb` | {'int': 5186} |
| `processes` | {'int': 5186} |
| `pssFallbackProcesses` | {'int': 5186} |
| `pssShmemKb` | {'int': 5186} |
| `shmemKb` | {'int': 5186} |
| `systemdProcesses` | {'int': 5186} |
| `systemdPssKb` | {'int': 5186} |
| `tmpfsDevShmKb` | {'int': 5186} |
| `tmpfsOtherKb` | {'int': 5186} |
| `tmpfsRunKb` | {'int': 5186} |
| `tmpfsRunUserKb` | {'int': 5186} |
| `tmpfsTailnetKb` | {'int': 5186} |
| `tmpfsTotalUsedKb` | {'int': 5186} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5186} |
| `boundedLogPssKb` | {'int': 5186} |
| `boxNodeOtherPssKb` | {'int': 5186} |
| `boxSystemPssKb` | {'int': 5186} |
| `cookiePersistPssKb` | {'int': 5186} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5186} |
| `desktopOtherPssKb` | {'int': 5186} |
| `egressTunnelPssKb` | {'int': 5186} |
| `execDaemonPrimaryPssKb` | {'int': 5186} |
| `execDaemonWindowProcesses` | {'int': 5186} |
| `execDaemonWindowPssKb` | {'int': 5186} |
| `exitWatchPssKb` | {'int': 5186} |
| `kind` | {'str': 5186} |
| `memoryTuning` | {'bool': 5186} |
| `memoryWatchPssKb` | {'int': 5186} |
| `picomPssKb` | {'int': 5186} |
| `playwrightServerPssKb` | {'int': 5186} |
| `playwrightWorkerPssKb` | {'int': 5186} |
| `sandHostPssKb` | {'int': 5186} |
| `sessionSyncPssKb` | {'int': 5186} |
| `storeFusePssKb` | {'int': 5186} |
| `supervisorPssKb` | {'int': 5186} |
| `systemdJournaldPssKb` | {'int': 5186} |
| `systemdOtherPssKb` | {'int': 5186} |
| `trustAnchorsPssKb` | {'int': 5186} |
| `uaGovernorPssKb` | {'int': 5186} |
| `unrecognizedNodeProcesses` | {'int': 5186} |
| `unrecognizedNodePssKb` | {'int': 5186} |
| `unrecognizedOtherPssKb` | {'int': 5186} |
| `webBotAuthPssKb` | {'int': 5186} |
| `websockifyPssKb` | {'int': 5186} |
| `windowRouterPssKb` | {'int': 5186} |
| `x11vncPssKb` | {'int': 5186} |
| `xfcePanelPssKb` | {'int': 5186} |
| `xfwm4PssKb` | {'int': 5186} |
| `xvfbPssKb` | {'int': 5186} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5186 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
