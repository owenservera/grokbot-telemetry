# sandbox_telemetry_parse — 2027-01-02 05:21:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7270743 lines=10386
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4690 |
| `process_role_sample` | 4690 |
| `store_fuse_start` | 994 |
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
| `chromeBrowserPssKb` | {'int': 4690} |
| `chromeGpuPssKb` | {'int': 4690} |
| `chromeOtherPssKb` | {'int': 4690} |
| `chromeProcesses` | {'int': 4690} |
| `chromeProfiles` | {'int': 4690} |
| `chromeRendererMaxPssKb` | {'int': 4690} |
| `chromeRendererPssKb` | {'int': 4690} |
| `chromeRenderers` | {'int': 4690} |
| `chromeTabs` | {'int': 4690} |
| `chromeTabsProbedProfiles` | {'int': 4690} |
| `chromeUtilityPssKb` | {'int': 4690} |
| `desktopPssKb` | {'int': 4690} |
| `hostPssKb` | {'int': 4690} |
| `initMode` | {'str': 4690} |
| `kind` | {'str': 4690} |
| `memAvailableKb` | {'int': 4690} |
| `memTotalKb` | {'int': 4690} |
| `memoryTuning` | {'bool': 4690} |
| `otherPssKb` | {'int': 4690} |
| `processes` | {'int': 4690} |
| `pssFallbackProcesses` | {'int': 4690} |
| `pssShmemKb` | {'int': 4690} |
| `shmemKb` | {'int': 4690} |
| `systemdProcesses` | {'int': 4690} |
| `systemdPssKb` | {'int': 4690} |
| `tmpfsDevShmKb` | {'int': 4690} |
| `tmpfsOtherKb` | {'int': 4690} |
| `tmpfsRunKb` | {'int': 4690} |
| `tmpfsRunUserKb` | {'int': 4690} |
| `tmpfsTailnetKb` | {'int': 4690} |
| `tmpfsTotalUsedKb` | {'int': 4690} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4690} |
| `boundedLogPssKb` | {'int': 4690} |
| `boxNodeOtherPssKb` | {'int': 4690} |
| `boxSystemPssKb` | {'int': 4690} |
| `cookiePersistPssKb` | {'int': 4690} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4690} |
| `desktopOtherPssKb` | {'int': 4690} |
| `egressTunnelPssKb` | {'int': 4690} |
| `execDaemonPrimaryPssKb` | {'int': 4690} |
| `execDaemonWindowProcesses` | {'int': 4690} |
| `execDaemonWindowPssKb` | {'int': 4690} |
| `exitWatchPssKb` | {'int': 4690} |
| `kind` | {'str': 4690} |
| `memoryTuning` | {'bool': 4690} |
| `memoryWatchPssKb` | {'int': 4690} |
| `picomPssKb` | {'int': 4690} |
| `playwrightServerPssKb` | {'int': 4690} |
| `playwrightWorkerPssKb` | {'int': 4690} |
| `sandHostPssKb` | {'int': 4690} |
| `sessionSyncPssKb` | {'int': 4690} |
| `storeFusePssKb` | {'int': 4690} |
| `supervisorPssKb` | {'int': 4690} |
| `systemdJournaldPssKb` | {'int': 4690} |
| `systemdOtherPssKb` | {'int': 4690} |
| `trustAnchorsPssKb` | {'int': 4690} |
| `uaGovernorPssKb` | {'int': 4690} |
| `unrecognizedNodeProcesses` | {'int': 4690} |
| `unrecognizedNodePssKb` | {'int': 4690} |
| `unrecognizedOtherPssKb` | {'int': 4690} |
| `webBotAuthPssKb` | {'int': 4690} |
| `websockifyPssKb` | {'int': 4690} |
| `windowRouterPssKb` | {'int': 4690} |
| `x11vncPssKb` | {'int': 4690} |
| `xfcePanelPssKb` | {'int': 4690} |
| `xfwm4PssKb` | {'int': 4690} |
| `xvfbPssKb` | {'int': 4690} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 994} |
| `kind` | {'str': 994} |
| `source` | {'str': 994} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4690 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
