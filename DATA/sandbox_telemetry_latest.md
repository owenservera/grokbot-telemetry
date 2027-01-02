# sandbox_telemetry_parse — 2027-01-02 08:44:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7488030 lines=10699
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4830 |
| `process_role_sample` | 4830 |
| `store_fuse_start` | 1027 |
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
| `chromeBrowserPssKb` | {'int': 4830} |
| `chromeGpuPssKb` | {'int': 4830} |
| `chromeOtherPssKb` | {'int': 4830} |
| `chromeProcesses` | {'int': 4830} |
| `chromeProfiles` | {'int': 4830} |
| `chromeRendererMaxPssKb` | {'int': 4830} |
| `chromeRendererPssKb` | {'int': 4830} |
| `chromeRenderers` | {'int': 4830} |
| `chromeTabs` | {'int': 4830} |
| `chromeTabsProbedProfiles` | {'int': 4830} |
| `chromeUtilityPssKb` | {'int': 4830} |
| `desktopPssKb` | {'int': 4830} |
| `hostPssKb` | {'int': 4830} |
| `initMode` | {'str': 4830} |
| `kind` | {'str': 4830} |
| `memAvailableKb` | {'int': 4830} |
| `memTotalKb` | {'int': 4830} |
| `memoryTuning` | {'bool': 4830} |
| `otherPssKb` | {'int': 4830} |
| `processes` | {'int': 4830} |
| `pssFallbackProcesses` | {'int': 4830} |
| `pssShmemKb` | {'int': 4830} |
| `shmemKb` | {'int': 4830} |
| `systemdProcesses` | {'int': 4830} |
| `systemdPssKb` | {'int': 4830} |
| `tmpfsDevShmKb` | {'int': 4830} |
| `tmpfsOtherKb` | {'int': 4830} |
| `tmpfsRunKb` | {'int': 4830} |
| `tmpfsRunUserKb` | {'int': 4830} |
| `tmpfsTailnetKb` | {'int': 4830} |
| `tmpfsTotalUsedKb` | {'int': 4830} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4830} |
| `boundedLogPssKb` | {'int': 4830} |
| `boxNodeOtherPssKb` | {'int': 4830} |
| `boxSystemPssKb` | {'int': 4830} |
| `cookiePersistPssKb` | {'int': 4830} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4830} |
| `desktopOtherPssKb` | {'int': 4830} |
| `egressTunnelPssKb` | {'int': 4830} |
| `execDaemonPrimaryPssKb` | {'int': 4830} |
| `execDaemonWindowProcesses` | {'int': 4830} |
| `execDaemonWindowPssKb` | {'int': 4830} |
| `exitWatchPssKb` | {'int': 4830} |
| `kind` | {'str': 4830} |
| `memoryTuning` | {'bool': 4830} |
| `memoryWatchPssKb` | {'int': 4830} |
| `picomPssKb` | {'int': 4830} |
| `playwrightServerPssKb` | {'int': 4830} |
| `playwrightWorkerPssKb` | {'int': 4830} |
| `sandHostPssKb` | {'int': 4830} |
| `sessionSyncPssKb` | {'int': 4830} |
| `storeFusePssKb` | {'int': 4830} |
| `supervisorPssKb` | {'int': 4830} |
| `systemdJournaldPssKb` | {'int': 4830} |
| `systemdOtherPssKb` | {'int': 4830} |
| `trustAnchorsPssKb` | {'int': 4830} |
| `uaGovernorPssKb` | {'int': 4830} |
| `unrecognizedNodeProcesses` | {'int': 4830} |
| `unrecognizedNodePssKb` | {'int': 4830} |
| `unrecognizedOtherPssKb` | {'int': 4830} |
| `webBotAuthPssKb` | {'int': 4830} |
| `websockifyPssKb` | {'int': 4830} |
| `windowRouterPssKb` | {'int': 4830} |
| `x11vncPssKb` | {'int': 4830} |
| `xfcePanelPssKb` | {'int': 4830} |
| `xfwm4PssKb` | {'int': 4830} |
| `xvfbPssKb` | {'int': 4830} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1027} |
| `kind` | {'str': 1027} |
| `source` | {'str': 1027} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4830 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
