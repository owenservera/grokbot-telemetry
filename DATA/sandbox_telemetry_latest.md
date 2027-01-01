# sandbox_telemetry_parse — 2027-01-02 00:23:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6931791 lines=9908
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4471 |
| `process_role_sample` | 4471 |
| `store_fuse_start` | 954 |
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
| `chromeBrowserPssKb` | {'int': 4471} |
| `chromeGpuPssKb` | {'int': 4471} |
| `chromeOtherPssKb` | {'int': 4471} |
| `chromeProcesses` | {'int': 4471} |
| `chromeProfiles` | {'int': 4471} |
| `chromeRendererMaxPssKb` | {'int': 4471} |
| `chromeRendererPssKb` | {'int': 4471} |
| `chromeRenderers` | {'int': 4471} |
| `chromeTabs` | {'int': 4471} |
| `chromeTabsProbedProfiles` | {'int': 4471} |
| `chromeUtilityPssKb` | {'int': 4471} |
| `desktopPssKb` | {'int': 4471} |
| `hostPssKb` | {'int': 4471} |
| `initMode` | {'str': 4471} |
| `kind` | {'str': 4471} |
| `memAvailableKb` | {'int': 4471} |
| `memTotalKb` | {'int': 4471} |
| `memoryTuning` | {'bool': 4471} |
| `otherPssKb` | {'int': 4471} |
| `processes` | {'int': 4471} |
| `pssFallbackProcesses` | {'int': 4471} |
| `pssShmemKb` | {'int': 4471} |
| `shmemKb` | {'int': 4471} |
| `systemdProcesses` | {'int': 4471} |
| `systemdPssKb` | {'int': 4471} |
| `tmpfsDevShmKb` | {'int': 4471} |
| `tmpfsOtherKb` | {'int': 4471} |
| `tmpfsRunKb` | {'int': 4471} |
| `tmpfsRunUserKb` | {'int': 4471} |
| `tmpfsTailnetKb` | {'int': 4471} |
| `tmpfsTotalUsedKb` | {'int': 4471} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4471} |
| `boundedLogPssKb` | {'int': 4471} |
| `boxNodeOtherPssKb` | {'int': 4471} |
| `boxSystemPssKb` | {'int': 4471} |
| `cookiePersistPssKb` | {'int': 4471} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4471} |
| `desktopOtherPssKb` | {'int': 4471} |
| `egressTunnelPssKb` | {'int': 4471} |
| `execDaemonPrimaryPssKb` | {'int': 4471} |
| `execDaemonWindowProcesses` | {'int': 4471} |
| `execDaemonWindowPssKb` | {'int': 4471} |
| `exitWatchPssKb` | {'int': 4471} |
| `kind` | {'str': 4471} |
| `memoryTuning` | {'bool': 4471} |
| `memoryWatchPssKb` | {'int': 4471} |
| `picomPssKb` | {'int': 4471} |
| `playwrightServerPssKb` | {'int': 4471} |
| `playwrightWorkerPssKb` | {'int': 4471} |
| `sandHostPssKb` | {'int': 4471} |
| `sessionSyncPssKb` | {'int': 4471} |
| `storeFusePssKb` | {'int': 4471} |
| `supervisorPssKb` | {'int': 4471} |
| `systemdJournaldPssKb` | {'int': 4471} |
| `systemdOtherPssKb` | {'int': 4471} |
| `trustAnchorsPssKb` | {'int': 4471} |
| `uaGovernorPssKb` | {'int': 4471} |
| `unrecognizedNodeProcesses` | {'int': 4471} |
| `unrecognizedNodePssKb` | {'int': 4471} |
| `unrecognizedOtherPssKb` | {'int': 4471} |
| `webBotAuthPssKb` | {'int': 4471} |
| `websockifyPssKb` | {'int': 4471} |
| `windowRouterPssKb` | {'int': 4471} |
| `x11vncPssKb` | {'int': 4471} |
| `xfcePanelPssKb` | {'int': 4471} |
| `xfwm4PssKb` | {'int': 4471} |
| `xvfbPssKb` | {'int': 4471} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 954} |
| `kind` | {'str': 954} |
| `source` | {'str': 954} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4471 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
