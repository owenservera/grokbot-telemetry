# sandbox_telemetry_parse — 2027-01-01 12:22:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6171814 lines=8819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3981 |
| `process_role_sample` | 3981 |
| `store_fuse_start` | 845 |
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
| `chromeBrowserPssKb` | {'int': 3981} |
| `chromeGpuPssKb` | {'int': 3981} |
| `chromeOtherPssKb` | {'int': 3981} |
| `chromeProcesses` | {'int': 3981} |
| `chromeProfiles` | {'int': 3981} |
| `chromeRendererMaxPssKb` | {'int': 3981} |
| `chromeRendererPssKb` | {'int': 3981} |
| `chromeRenderers` | {'int': 3981} |
| `chromeTabs` | {'int': 3981} |
| `chromeTabsProbedProfiles` | {'int': 3981} |
| `chromeUtilityPssKb` | {'int': 3981} |
| `desktopPssKb` | {'int': 3981} |
| `hostPssKb` | {'int': 3981} |
| `initMode` | {'str': 3981} |
| `kind` | {'str': 3981} |
| `memAvailableKb` | {'int': 3981} |
| `memTotalKb` | {'int': 3981} |
| `memoryTuning` | {'bool': 3981} |
| `otherPssKb` | {'int': 3981} |
| `processes` | {'int': 3981} |
| `pssFallbackProcesses` | {'int': 3981} |
| `pssShmemKb` | {'int': 3981} |
| `shmemKb` | {'int': 3981} |
| `systemdProcesses` | {'int': 3981} |
| `systemdPssKb` | {'int': 3981} |
| `tmpfsDevShmKb` | {'int': 3981} |
| `tmpfsOtherKb` | {'int': 3981} |
| `tmpfsRunKb` | {'int': 3981} |
| `tmpfsRunUserKb` | {'int': 3981} |
| `tmpfsTailnetKb` | {'int': 3981} |
| `tmpfsTotalUsedKb` | {'int': 3981} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3981} |
| `boundedLogPssKb` | {'int': 3981} |
| `boxNodeOtherPssKb` | {'int': 3981} |
| `boxSystemPssKb` | {'int': 3981} |
| `cookiePersistPssKb` | {'int': 3981} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3981} |
| `desktopOtherPssKb` | {'int': 3981} |
| `egressTunnelPssKb` | {'int': 3981} |
| `execDaemonPrimaryPssKb` | {'int': 3981} |
| `execDaemonWindowProcesses` | {'int': 3981} |
| `execDaemonWindowPssKb` | {'int': 3981} |
| `exitWatchPssKb` | {'int': 3981} |
| `kind` | {'str': 3981} |
| `memoryTuning` | {'bool': 3981} |
| `memoryWatchPssKb` | {'int': 3981} |
| `picomPssKb` | {'int': 3981} |
| `playwrightServerPssKb` | {'int': 3981} |
| `playwrightWorkerPssKb` | {'int': 3981} |
| `sandHostPssKb` | {'int': 3981} |
| `sessionSyncPssKb` | {'int': 3981} |
| `storeFusePssKb` | {'int': 3981} |
| `supervisorPssKb` | {'int': 3981} |
| `systemdJournaldPssKb` | {'int': 3981} |
| `systemdOtherPssKb` | {'int': 3981} |
| `trustAnchorsPssKb` | {'int': 3981} |
| `uaGovernorPssKb` | {'int': 3981} |
| `unrecognizedNodeProcesses` | {'int': 3981} |
| `unrecognizedNodePssKb` | {'int': 3981} |
| `unrecognizedOtherPssKb` | {'int': 3981} |
| `webBotAuthPssKb` | {'int': 3981} |
| `websockifyPssKb` | {'int': 3981} |
| `windowRouterPssKb` | {'int': 3981} |
| `x11vncPssKb` | {'int': 3981} |
| `xfcePanelPssKb` | {'int': 3981} |
| `xfwm4PssKb` | {'int': 3981} |
| `xvfbPssKb` | {'int': 3981} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 845} |
| `kind` | {'str': 845} |
| `source` | {'str': 845} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3981 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
