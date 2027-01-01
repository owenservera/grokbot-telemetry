# sandbox_telemetry_parse — 2027-01-01 07:26:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5871960 lines=8382
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3788 |
| `process_role_sample` | 3788 |
| `store_fuse_start` | 794 |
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
| `chromeBrowserPssKb` | {'int': 3788} |
| `chromeGpuPssKb` | {'int': 3788} |
| `chromeOtherPssKb` | {'int': 3788} |
| `chromeProcesses` | {'int': 3788} |
| `chromeProfiles` | {'int': 3788} |
| `chromeRendererMaxPssKb` | {'int': 3788} |
| `chromeRendererPssKb` | {'int': 3788} |
| `chromeRenderers` | {'int': 3788} |
| `chromeTabs` | {'int': 3788} |
| `chromeTabsProbedProfiles` | {'int': 3788} |
| `chromeUtilityPssKb` | {'int': 3788} |
| `desktopPssKb` | {'int': 3788} |
| `hostPssKb` | {'int': 3788} |
| `initMode` | {'str': 3788} |
| `kind` | {'str': 3788} |
| `memAvailableKb` | {'int': 3788} |
| `memTotalKb` | {'int': 3788} |
| `memoryTuning` | {'bool': 3788} |
| `otherPssKb` | {'int': 3788} |
| `processes` | {'int': 3788} |
| `pssFallbackProcesses` | {'int': 3788} |
| `pssShmemKb` | {'int': 3788} |
| `shmemKb` | {'int': 3788} |
| `systemdProcesses` | {'int': 3788} |
| `systemdPssKb` | {'int': 3788} |
| `tmpfsDevShmKb` | {'int': 3788} |
| `tmpfsOtherKb` | {'int': 3788} |
| `tmpfsRunKb` | {'int': 3788} |
| `tmpfsRunUserKb` | {'int': 3788} |
| `tmpfsTailnetKb` | {'int': 3788} |
| `tmpfsTotalUsedKb` | {'int': 3788} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3788} |
| `boundedLogPssKb` | {'int': 3788} |
| `boxNodeOtherPssKb` | {'int': 3788} |
| `boxSystemPssKb` | {'int': 3788} |
| `cookiePersistPssKb` | {'int': 3788} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3788} |
| `desktopOtherPssKb` | {'int': 3788} |
| `egressTunnelPssKb` | {'int': 3788} |
| `execDaemonPrimaryPssKb` | {'int': 3788} |
| `execDaemonWindowProcesses` | {'int': 3788} |
| `execDaemonWindowPssKb` | {'int': 3788} |
| `exitWatchPssKb` | {'int': 3788} |
| `kind` | {'str': 3788} |
| `memoryTuning` | {'bool': 3788} |
| `memoryWatchPssKb` | {'int': 3788} |
| `picomPssKb` | {'int': 3788} |
| `playwrightServerPssKb` | {'int': 3788} |
| `playwrightWorkerPssKb` | {'int': 3788} |
| `sandHostPssKb` | {'int': 3788} |
| `sessionSyncPssKb` | {'int': 3788} |
| `storeFusePssKb` | {'int': 3788} |
| `supervisorPssKb` | {'int': 3788} |
| `systemdJournaldPssKb` | {'int': 3788} |
| `systemdOtherPssKb` | {'int': 3788} |
| `trustAnchorsPssKb` | {'int': 3788} |
| `uaGovernorPssKb` | {'int': 3788} |
| `unrecognizedNodeProcesses` | {'int': 3788} |
| `unrecognizedNodePssKb` | {'int': 3788} |
| `unrecognizedOtherPssKb` | {'int': 3788} |
| `webBotAuthPssKb` | {'int': 3788} |
| `websockifyPssKb` | {'int': 3788} |
| `windowRouterPssKb` | {'int': 3788} |
| `x11vncPssKb` | {'int': 3788} |
| `xfcePanelPssKb` | {'int': 3788} |
| `xfwm4PssKb` | {'int': 3788} |
| `xvfbPssKb` | {'int': 3788} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 794} |
| `kind` | {'str': 794} |
| `source` | {'str': 794} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3788 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
