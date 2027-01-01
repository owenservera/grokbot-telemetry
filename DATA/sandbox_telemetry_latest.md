# sandbox_telemetry_parse — 2027-01-01 10:13:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6036707 lines=8623
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3894 |
| `process_role_sample` | 3894 |
| `store_fuse_start` | 823 |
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
| `chromeBrowserPssKb` | {'int': 3894} |
| `chromeGpuPssKb` | {'int': 3894} |
| `chromeOtherPssKb` | {'int': 3894} |
| `chromeProcesses` | {'int': 3894} |
| `chromeProfiles` | {'int': 3894} |
| `chromeRendererMaxPssKb` | {'int': 3894} |
| `chromeRendererPssKb` | {'int': 3894} |
| `chromeRenderers` | {'int': 3894} |
| `chromeTabs` | {'int': 3894} |
| `chromeTabsProbedProfiles` | {'int': 3894} |
| `chromeUtilityPssKb` | {'int': 3894} |
| `desktopPssKb` | {'int': 3894} |
| `hostPssKb` | {'int': 3894} |
| `initMode` | {'str': 3894} |
| `kind` | {'str': 3894} |
| `memAvailableKb` | {'int': 3894} |
| `memTotalKb` | {'int': 3894} |
| `memoryTuning` | {'bool': 3894} |
| `otherPssKb` | {'int': 3894} |
| `processes` | {'int': 3894} |
| `pssFallbackProcesses` | {'int': 3894} |
| `pssShmemKb` | {'int': 3894} |
| `shmemKb` | {'int': 3894} |
| `systemdProcesses` | {'int': 3894} |
| `systemdPssKb` | {'int': 3894} |
| `tmpfsDevShmKb` | {'int': 3894} |
| `tmpfsOtherKb` | {'int': 3894} |
| `tmpfsRunKb` | {'int': 3894} |
| `tmpfsRunUserKb` | {'int': 3894} |
| `tmpfsTailnetKb` | {'int': 3894} |
| `tmpfsTotalUsedKb` | {'int': 3894} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3894} |
| `boundedLogPssKb` | {'int': 3894} |
| `boxNodeOtherPssKb` | {'int': 3894} |
| `boxSystemPssKb` | {'int': 3894} |
| `cookiePersistPssKb` | {'int': 3894} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3894} |
| `desktopOtherPssKb` | {'int': 3894} |
| `egressTunnelPssKb` | {'int': 3894} |
| `execDaemonPrimaryPssKb` | {'int': 3894} |
| `execDaemonWindowProcesses` | {'int': 3894} |
| `execDaemonWindowPssKb` | {'int': 3894} |
| `exitWatchPssKb` | {'int': 3894} |
| `kind` | {'str': 3894} |
| `memoryTuning` | {'bool': 3894} |
| `memoryWatchPssKb` | {'int': 3894} |
| `picomPssKb` | {'int': 3894} |
| `playwrightServerPssKb` | {'int': 3894} |
| `playwrightWorkerPssKb` | {'int': 3894} |
| `sandHostPssKb` | {'int': 3894} |
| `sessionSyncPssKb` | {'int': 3894} |
| `storeFusePssKb` | {'int': 3894} |
| `supervisorPssKb` | {'int': 3894} |
| `systemdJournaldPssKb` | {'int': 3894} |
| `systemdOtherPssKb` | {'int': 3894} |
| `trustAnchorsPssKb` | {'int': 3894} |
| `uaGovernorPssKb` | {'int': 3894} |
| `unrecognizedNodeProcesses` | {'int': 3894} |
| `unrecognizedNodePssKb` | {'int': 3894} |
| `unrecognizedOtherPssKb` | {'int': 3894} |
| `webBotAuthPssKb` | {'int': 3894} |
| `websockifyPssKb` | {'int': 3894} |
| `windowRouterPssKb` | {'int': 3894} |
| `x11vncPssKb` | {'int': 3894} |
| `xfcePanelPssKb` | {'int': 3894} |
| `xfwm4PssKb` | {'int': 3894} |
| `xvfbPssKb` | {'int': 3894} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 823} |
| `kind` | {'str': 823} |
| `source` | {'str': 823} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3894 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
