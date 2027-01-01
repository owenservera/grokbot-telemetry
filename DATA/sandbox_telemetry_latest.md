# sandbox_telemetry_parse — 2027-01-01 01:54:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5504120 lines=7852
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3551 |
| `process_role_sample` | 3551 |
| `store_fuse_start` | 738 |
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
| `chromeBrowserPssKb` | {'int': 3551} |
| `chromeGpuPssKb` | {'int': 3551} |
| `chromeOtherPssKb` | {'int': 3551} |
| `chromeProcesses` | {'int': 3551} |
| `chromeProfiles` | {'int': 3551} |
| `chromeRendererMaxPssKb` | {'int': 3551} |
| `chromeRendererPssKb` | {'int': 3551} |
| `chromeRenderers` | {'int': 3551} |
| `chromeTabs` | {'int': 3551} |
| `chromeTabsProbedProfiles` | {'int': 3551} |
| `chromeUtilityPssKb` | {'int': 3551} |
| `desktopPssKb` | {'int': 3551} |
| `hostPssKb` | {'int': 3551} |
| `initMode` | {'str': 3551} |
| `kind` | {'str': 3551} |
| `memAvailableKb` | {'int': 3551} |
| `memTotalKb` | {'int': 3551} |
| `memoryTuning` | {'bool': 3551} |
| `otherPssKb` | {'int': 3551} |
| `processes` | {'int': 3551} |
| `pssFallbackProcesses` | {'int': 3551} |
| `pssShmemKb` | {'int': 3551} |
| `shmemKb` | {'int': 3551} |
| `systemdProcesses` | {'int': 3551} |
| `systemdPssKb` | {'int': 3551} |
| `tmpfsDevShmKb` | {'int': 3551} |
| `tmpfsOtherKb` | {'int': 3551} |
| `tmpfsRunKb` | {'int': 3551} |
| `tmpfsRunUserKb` | {'int': 3551} |
| `tmpfsTailnetKb` | {'int': 3551} |
| `tmpfsTotalUsedKb` | {'int': 3551} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3551} |
| `boundedLogPssKb` | {'int': 3551} |
| `boxNodeOtherPssKb` | {'int': 3551} |
| `boxSystemPssKb` | {'int': 3551} |
| `cookiePersistPssKb` | {'int': 3551} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3551} |
| `desktopOtherPssKb` | {'int': 3551} |
| `egressTunnelPssKb` | {'int': 3551} |
| `execDaemonPrimaryPssKb` | {'int': 3551} |
| `execDaemonWindowProcesses` | {'int': 3551} |
| `execDaemonWindowPssKb` | {'int': 3551} |
| `exitWatchPssKb` | {'int': 3551} |
| `kind` | {'str': 3551} |
| `memoryTuning` | {'bool': 3551} |
| `memoryWatchPssKb` | {'int': 3551} |
| `picomPssKb` | {'int': 3551} |
| `playwrightServerPssKb` | {'int': 3551} |
| `playwrightWorkerPssKb` | {'int': 3551} |
| `sandHostPssKb` | {'int': 3551} |
| `sessionSyncPssKb` | {'int': 3551} |
| `storeFusePssKb` | {'int': 3551} |
| `supervisorPssKb` | {'int': 3551} |
| `systemdJournaldPssKb` | {'int': 3551} |
| `systemdOtherPssKb` | {'int': 3551} |
| `trustAnchorsPssKb` | {'int': 3551} |
| `uaGovernorPssKb` | {'int': 3551} |
| `unrecognizedNodeProcesses` | {'int': 3551} |
| `unrecognizedNodePssKb` | {'int': 3551} |
| `unrecognizedOtherPssKb` | {'int': 3551} |
| `webBotAuthPssKb` | {'int': 3551} |
| `websockifyPssKb` | {'int': 3551} |
| `windowRouterPssKb` | {'int': 3551} |
| `x11vncPssKb` | {'int': 3551} |
| `xfcePanelPssKb` | {'int': 3551} |
| `xfwm4PssKb` | {'int': 3551} |
| `xvfbPssKb` | {'int': 3551} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 738} |
| `kind` | {'str': 738} |
| `source` | {'str': 738} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3551 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
