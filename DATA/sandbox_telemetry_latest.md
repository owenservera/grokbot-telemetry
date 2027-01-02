# sandbox_telemetry_parse — 2027-01-02 05:19:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7267677 lines=10382
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4688 |
| `process_role_sample` | 4688 |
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
| `chromeBrowserPssKb` | {'int': 4688} |
| `chromeGpuPssKb` | {'int': 4688} |
| `chromeOtherPssKb` | {'int': 4688} |
| `chromeProcesses` | {'int': 4688} |
| `chromeProfiles` | {'int': 4688} |
| `chromeRendererMaxPssKb` | {'int': 4688} |
| `chromeRendererPssKb` | {'int': 4688} |
| `chromeRenderers` | {'int': 4688} |
| `chromeTabs` | {'int': 4688} |
| `chromeTabsProbedProfiles` | {'int': 4688} |
| `chromeUtilityPssKb` | {'int': 4688} |
| `desktopPssKb` | {'int': 4688} |
| `hostPssKb` | {'int': 4688} |
| `initMode` | {'str': 4688} |
| `kind` | {'str': 4688} |
| `memAvailableKb` | {'int': 4688} |
| `memTotalKb` | {'int': 4688} |
| `memoryTuning` | {'bool': 4688} |
| `otherPssKb` | {'int': 4688} |
| `processes` | {'int': 4688} |
| `pssFallbackProcesses` | {'int': 4688} |
| `pssShmemKb` | {'int': 4688} |
| `shmemKb` | {'int': 4688} |
| `systemdProcesses` | {'int': 4688} |
| `systemdPssKb` | {'int': 4688} |
| `tmpfsDevShmKb` | {'int': 4688} |
| `tmpfsOtherKb` | {'int': 4688} |
| `tmpfsRunKb` | {'int': 4688} |
| `tmpfsRunUserKb` | {'int': 4688} |
| `tmpfsTailnetKb` | {'int': 4688} |
| `tmpfsTotalUsedKb` | {'int': 4688} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4688} |
| `boundedLogPssKb` | {'int': 4688} |
| `boxNodeOtherPssKb` | {'int': 4688} |
| `boxSystemPssKb` | {'int': 4688} |
| `cookiePersistPssKb` | {'int': 4688} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4688} |
| `desktopOtherPssKb` | {'int': 4688} |
| `egressTunnelPssKb` | {'int': 4688} |
| `execDaemonPrimaryPssKb` | {'int': 4688} |
| `execDaemonWindowProcesses` | {'int': 4688} |
| `execDaemonWindowPssKb` | {'int': 4688} |
| `exitWatchPssKb` | {'int': 4688} |
| `kind` | {'str': 4688} |
| `memoryTuning` | {'bool': 4688} |
| `memoryWatchPssKb` | {'int': 4688} |
| `picomPssKb` | {'int': 4688} |
| `playwrightServerPssKb` | {'int': 4688} |
| `playwrightWorkerPssKb` | {'int': 4688} |
| `sandHostPssKb` | {'int': 4688} |
| `sessionSyncPssKb` | {'int': 4688} |
| `storeFusePssKb` | {'int': 4688} |
| `supervisorPssKb` | {'int': 4688} |
| `systemdJournaldPssKb` | {'int': 4688} |
| `systemdOtherPssKb` | {'int': 4688} |
| `trustAnchorsPssKb` | {'int': 4688} |
| `uaGovernorPssKb` | {'int': 4688} |
| `unrecognizedNodeProcesses` | {'int': 4688} |
| `unrecognizedNodePssKb` | {'int': 4688} |
| `unrecognizedOtherPssKb` | {'int': 4688} |
| `webBotAuthPssKb` | {'int': 4688} |
| `websockifyPssKb` | {'int': 4688} |
| `windowRouterPssKb` | {'int': 4688} |
| `x11vncPssKb` | {'int': 4688} |
| `xfcePanelPssKb` | {'int': 4688} |
| `xfwm4PssKb` | {'int': 4688} |
| `xvfbPssKb` | {'int': 4688} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 994} |
| `kind` | {'str': 994} |
| `source` | {'str': 994} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4688 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
