# sandbox_telemetry_parse — 2027-01-02 01:08:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6990330 lines=9988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4509 |
| `process_role_sample` | 4509 |
| `store_fuse_start` | 958 |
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
| `chromeBrowserPssKb` | {'int': 4509} |
| `chromeGpuPssKb` | {'int': 4509} |
| `chromeOtherPssKb` | {'int': 4509} |
| `chromeProcesses` | {'int': 4509} |
| `chromeProfiles` | {'int': 4509} |
| `chromeRendererMaxPssKb` | {'int': 4509} |
| `chromeRendererPssKb` | {'int': 4509} |
| `chromeRenderers` | {'int': 4509} |
| `chromeTabs` | {'int': 4509} |
| `chromeTabsProbedProfiles` | {'int': 4509} |
| `chromeUtilityPssKb` | {'int': 4509} |
| `desktopPssKb` | {'int': 4509} |
| `hostPssKb` | {'int': 4509} |
| `initMode` | {'str': 4509} |
| `kind` | {'str': 4509} |
| `memAvailableKb` | {'int': 4509} |
| `memTotalKb` | {'int': 4509} |
| `memoryTuning` | {'bool': 4509} |
| `otherPssKb` | {'int': 4509} |
| `processes` | {'int': 4509} |
| `pssFallbackProcesses` | {'int': 4509} |
| `pssShmemKb` | {'int': 4509} |
| `shmemKb` | {'int': 4509} |
| `systemdProcesses` | {'int': 4509} |
| `systemdPssKb` | {'int': 4509} |
| `tmpfsDevShmKb` | {'int': 4509} |
| `tmpfsOtherKb` | {'int': 4509} |
| `tmpfsRunKb` | {'int': 4509} |
| `tmpfsRunUserKb` | {'int': 4509} |
| `tmpfsTailnetKb` | {'int': 4509} |
| `tmpfsTotalUsedKb` | {'int': 4509} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4509} |
| `boundedLogPssKb` | {'int': 4509} |
| `boxNodeOtherPssKb` | {'int': 4509} |
| `boxSystemPssKb` | {'int': 4509} |
| `cookiePersistPssKb` | {'int': 4509} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4509} |
| `desktopOtherPssKb` | {'int': 4509} |
| `egressTunnelPssKb` | {'int': 4509} |
| `execDaemonPrimaryPssKb` | {'int': 4509} |
| `execDaemonWindowProcesses` | {'int': 4509} |
| `execDaemonWindowPssKb` | {'int': 4509} |
| `exitWatchPssKb` | {'int': 4509} |
| `kind` | {'str': 4509} |
| `memoryTuning` | {'bool': 4509} |
| `memoryWatchPssKb` | {'int': 4509} |
| `picomPssKb` | {'int': 4509} |
| `playwrightServerPssKb` | {'int': 4509} |
| `playwrightWorkerPssKb` | {'int': 4509} |
| `sandHostPssKb` | {'int': 4509} |
| `sessionSyncPssKb` | {'int': 4509} |
| `storeFusePssKb` | {'int': 4509} |
| `supervisorPssKb` | {'int': 4509} |
| `systemdJournaldPssKb` | {'int': 4509} |
| `systemdOtherPssKb` | {'int': 4509} |
| `trustAnchorsPssKb` | {'int': 4509} |
| `uaGovernorPssKb` | {'int': 4509} |
| `unrecognizedNodeProcesses` | {'int': 4509} |
| `unrecognizedNodePssKb` | {'int': 4509} |
| `unrecognizedOtherPssKb` | {'int': 4509} |
| `webBotAuthPssKb` | {'int': 4509} |
| `websockifyPssKb` | {'int': 4509} |
| `windowRouterPssKb` | {'int': 4509} |
| `x11vncPssKb` | {'int': 4509} |
| `xfcePanelPssKb` | {'int': 4509} |
| `xfwm4PssKb` | {'int': 4509} |
| `xvfbPssKb` | {'int': 4509} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 958} |
| `kind` | {'str': 958} |
| `source` | {'str': 958} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4509 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
