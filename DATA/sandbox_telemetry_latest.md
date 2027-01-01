# sandbox_telemetry_parse — 2027-01-01 16:25:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6442814 lines=9203
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4156 |
| `process_role_sample` | 4156 |
| `store_fuse_start` | 879 |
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
| `chromeBrowserPssKb` | {'int': 4156} |
| `chromeGpuPssKb` | {'int': 4156} |
| `chromeOtherPssKb` | {'int': 4156} |
| `chromeProcesses` | {'int': 4156} |
| `chromeProfiles` | {'int': 4156} |
| `chromeRendererMaxPssKb` | {'int': 4156} |
| `chromeRendererPssKb` | {'int': 4156} |
| `chromeRenderers` | {'int': 4156} |
| `chromeTabs` | {'int': 4156} |
| `chromeTabsProbedProfiles` | {'int': 4156} |
| `chromeUtilityPssKb` | {'int': 4156} |
| `desktopPssKb` | {'int': 4156} |
| `hostPssKb` | {'int': 4156} |
| `initMode` | {'str': 4156} |
| `kind` | {'str': 4156} |
| `memAvailableKb` | {'int': 4156} |
| `memTotalKb` | {'int': 4156} |
| `memoryTuning` | {'bool': 4156} |
| `otherPssKb` | {'int': 4156} |
| `processes` | {'int': 4156} |
| `pssFallbackProcesses` | {'int': 4156} |
| `pssShmemKb` | {'int': 4156} |
| `shmemKb` | {'int': 4156} |
| `systemdProcesses` | {'int': 4156} |
| `systemdPssKb` | {'int': 4156} |
| `tmpfsDevShmKb` | {'int': 4156} |
| `tmpfsOtherKb` | {'int': 4156} |
| `tmpfsRunKb` | {'int': 4156} |
| `tmpfsRunUserKb` | {'int': 4156} |
| `tmpfsTailnetKb` | {'int': 4156} |
| `tmpfsTotalUsedKb` | {'int': 4156} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4156} |
| `boundedLogPssKb` | {'int': 4156} |
| `boxNodeOtherPssKb` | {'int': 4156} |
| `boxSystemPssKb` | {'int': 4156} |
| `cookiePersistPssKb` | {'int': 4156} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4156} |
| `desktopOtherPssKb` | {'int': 4156} |
| `egressTunnelPssKb` | {'int': 4156} |
| `execDaemonPrimaryPssKb` | {'int': 4156} |
| `execDaemonWindowProcesses` | {'int': 4156} |
| `execDaemonWindowPssKb` | {'int': 4156} |
| `exitWatchPssKb` | {'int': 4156} |
| `kind` | {'str': 4156} |
| `memoryTuning` | {'bool': 4156} |
| `memoryWatchPssKb` | {'int': 4156} |
| `picomPssKb` | {'int': 4156} |
| `playwrightServerPssKb` | {'int': 4156} |
| `playwrightWorkerPssKb` | {'int': 4156} |
| `sandHostPssKb` | {'int': 4156} |
| `sessionSyncPssKb` | {'int': 4156} |
| `storeFusePssKb` | {'int': 4156} |
| `supervisorPssKb` | {'int': 4156} |
| `systemdJournaldPssKb` | {'int': 4156} |
| `systemdOtherPssKb` | {'int': 4156} |
| `trustAnchorsPssKb` | {'int': 4156} |
| `uaGovernorPssKb` | {'int': 4156} |
| `unrecognizedNodeProcesses` | {'int': 4156} |
| `unrecognizedNodePssKb` | {'int': 4156} |
| `unrecognizedOtherPssKb` | {'int': 4156} |
| `webBotAuthPssKb` | {'int': 4156} |
| `websockifyPssKb` | {'int': 4156} |
| `windowRouterPssKb` | {'int': 4156} |
| `x11vncPssKb` | {'int': 4156} |
| `xfcePanelPssKb` | {'int': 4156} |
| `xfwm4PssKb` | {'int': 4156} |
| `xvfbPssKb` | {'int': 4156} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 879} |
| `kind` | {'str': 879} |
| `source` | {'str': 879} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4156 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
