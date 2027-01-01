# sandbox_telemetry_parse — 2027-01-01 07:37:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5881312 lines=8396
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3794 |
| `process_role_sample` | 3794 |
| `store_fuse_start` | 796 |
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
| `chromeBrowserPssKb` | {'int': 3794} |
| `chromeGpuPssKb` | {'int': 3794} |
| `chromeOtherPssKb` | {'int': 3794} |
| `chromeProcesses` | {'int': 3794} |
| `chromeProfiles` | {'int': 3794} |
| `chromeRendererMaxPssKb` | {'int': 3794} |
| `chromeRendererPssKb` | {'int': 3794} |
| `chromeRenderers` | {'int': 3794} |
| `chromeTabs` | {'int': 3794} |
| `chromeTabsProbedProfiles` | {'int': 3794} |
| `chromeUtilityPssKb` | {'int': 3794} |
| `desktopPssKb` | {'int': 3794} |
| `hostPssKb` | {'int': 3794} |
| `initMode` | {'str': 3794} |
| `kind` | {'str': 3794} |
| `memAvailableKb` | {'int': 3794} |
| `memTotalKb` | {'int': 3794} |
| `memoryTuning` | {'bool': 3794} |
| `otherPssKb` | {'int': 3794} |
| `processes` | {'int': 3794} |
| `pssFallbackProcesses` | {'int': 3794} |
| `pssShmemKb` | {'int': 3794} |
| `shmemKb` | {'int': 3794} |
| `systemdProcesses` | {'int': 3794} |
| `systemdPssKb` | {'int': 3794} |
| `tmpfsDevShmKb` | {'int': 3794} |
| `tmpfsOtherKb` | {'int': 3794} |
| `tmpfsRunKb` | {'int': 3794} |
| `tmpfsRunUserKb` | {'int': 3794} |
| `tmpfsTailnetKb` | {'int': 3794} |
| `tmpfsTotalUsedKb` | {'int': 3794} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3794} |
| `boundedLogPssKb` | {'int': 3794} |
| `boxNodeOtherPssKb` | {'int': 3794} |
| `boxSystemPssKb` | {'int': 3794} |
| `cookiePersistPssKb` | {'int': 3794} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3794} |
| `desktopOtherPssKb` | {'int': 3794} |
| `egressTunnelPssKb` | {'int': 3794} |
| `execDaemonPrimaryPssKb` | {'int': 3794} |
| `execDaemonWindowProcesses` | {'int': 3794} |
| `execDaemonWindowPssKb` | {'int': 3794} |
| `exitWatchPssKb` | {'int': 3794} |
| `kind` | {'str': 3794} |
| `memoryTuning` | {'bool': 3794} |
| `memoryWatchPssKb` | {'int': 3794} |
| `picomPssKb` | {'int': 3794} |
| `playwrightServerPssKb` | {'int': 3794} |
| `playwrightWorkerPssKb` | {'int': 3794} |
| `sandHostPssKb` | {'int': 3794} |
| `sessionSyncPssKb` | {'int': 3794} |
| `storeFusePssKb` | {'int': 3794} |
| `supervisorPssKb` | {'int': 3794} |
| `systemdJournaldPssKb` | {'int': 3794} |
| `systemdOtherPssKb` | {'int': 3794} |
| `trustAnchorsPssKb` | {'int': 3794} |
| `uaGovernorPssKb` | {'int': 3794} |
| `unrecognizedNodeProcesses` | {'int': 3794} |
| `unrecognizedNodePssKb` | {'int': 3794} |
| `unrecognizedOtherPssKb` | {'int': 3794} |
| `webBotAuthPssKb` | {'int': 3794} |
| `websockifyPssKb` | {'int': 3794} |
| `windowRouterPssKb` | {'int': 3794} |
| `x11vncPssKb` | {'int': 3794} |
| `xfcePanelPssKb` | {'int': 3794} |
| `xfwm4PssKb` | {'int': 3794} |
| `xvfbPssKb` | {'int': 3794} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 796} |
| `kind` | {'str': 796} |
| `source` | {'str': 796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3794 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
