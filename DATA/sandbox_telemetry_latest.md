# sandbox_telemetry_parse — 2027-01-01 04:01:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5636097 lines=8043
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3636 |
| `process_role_sample` | 3636 |
| `store_fuse_start` | 759 |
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
| `chromeBrowserPssKb` | {'int': 3636} |
| `chromeGpuPssKb` | {'int': 3636} |
| `chromeOtherPssKb` | {'int': 3636} |
| `chromeProcesses` | {'int': 3636} |
| `chromeProfiles` | {'int': 3636} |
| `chromeRendererMaxPssKb` | {'int': 3636} |
| `chromeRendererPssKb` | {'int': 3636} |
| `chromeRenderers` | {'int': 3636} |
| `chromeTabs` | {'int': 3636} |
| `chromeTabsProbedProfiles` | {'int': 3636} |
| `chromeUtilityPssKb` | {'int': 3636} |
| `desktopPssKb` | {'int': 3636} |
| `hostPssKb` | {'int': 3636} |
| `initMode` | {'str': 3636} |
| `kind` | {'str': 3636} |
| `memAvailableKb` | {'int': 3636} |
| `memTotalKb` | {'int': 3636} |
| `memoryTuning` | {'bool': 3636} |
| `otherPssKb` | {'int': 3636} |
| `processes` | {'int': 3636} |
| `pssFallbackProcesses` | {'int': 3636} |
| `pssShmemKb` | {'int': 3636} |
| `shmemKb` | {'int': 3636} |
| `systemdProcesses` | {'int': 3636} |
| `systemdPssKb` | {'int': 3636} |
| `tmpfsDevShmKb` | {'int': 3636} |
| `tmpfsOtherKb` | {'int': 3636} |
| `tmpfsRunKb` | {'int': 3636} |
| `tmpfsRunUserKb` | {'int': 3636} |
| `tmpfsTailnetKb` | {'int': 3636} |
| `tmpfsTotalUsedKb` | {'int': 3636} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3636} |
| `boundedLogPssKb` | {'int': 3636} |
| `boxNodeOtherPssKb` | {'int': 3636} |
| `boxSystemPssKb` | {'int': 3636} |
| `cookiePersistPssKb` | {'int': 3636} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3636} |
| `desktopOtherPssKb` | {'int': 3636} |
| `egressTunnelPssKb` | {'int': 3636} |
| `execDaemonPrimaryPssKb` | {'int': 3636} |
| `execDaemonWindowProcesses` | {'int': 3636} |
| `execDaemonWindowPssKb` | {'int': 3636} |
| `exitWatchPssKb` | {'int': 3636} |
| `kind` | {'str': 3636} |
| `memoryTuning` | {'bool': 3636} |
| `memoryWatchPssKb` | {'int': 3636} |
| `picomPssKb` | {'int': 3636} |
| `playwrightServerPssKb` | {'int': 3636} |
| `playwrightWorkerPssKb` | {'int': 3636} |
| `sandHostPssKb` | {'int': 3636} |
| `sessionSyncPssKb` | {'int': 3636} |
| `storeFusePssKb` | {'int': 3636} |
| `supervisorPssKb` | {'int': 3636} |
| `systemdJournaldPssKb` | {'int': 3636} |
| `systemdOtherPssKb` | {'int': 3636} |
| `trustAnchorsPssKb` | {'int': 3636} |
| `uaGovernorPssKb` | {'int': 3636} |
| `unrecognizedNodeProcesses` | {'int': 3636} |
| `unrecognizedNodePssKb` | {'int': 3636} |
| `unrecognizedOtherPssKb` | {'int': 3636} |
| `webBotAuthPssKb` | {'int': 3636} |
| `websockifyPssKb` | {'int': 3636} |
| `windowRouterPssKb` | {'int': 3636} |
| `x11vncPssKb` | {'int': 3636} |
| `xfcePanelPssKb` | {'int': 3636} |
| `xfwm4PssKb` | {'int': 3636} |
| `xvfbPssKb` | {'int': 3636} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 759} |
| `kind` | {'str': 759} |
| `source` | {'str': 759} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3636 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
