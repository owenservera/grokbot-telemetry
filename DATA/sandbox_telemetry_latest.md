# sandbox_telemetry_parse — 2027-01-02 08:20:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7464801 lines=10666
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4815 |
| `process_role_sample` | 4815 |
| `store_fuse_start` | 1024 |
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
| `chromeBrowserPssKb` | {'int': 4815} |
| `chromeGpuPssKb` | {'int': 4815} |
| `chromeOtherPssKb` | {'int': 4815} |
| `chromeProcesses` | {'int': 4815} |
| `chromeProfiles` | {'int': 4815} |
| `chromeRendererMaxPssKb` | {'int': 4815} |
| `chromeRendererPssKb` | {'int': 4815} |
| `chromeRenderers` | {'int': 4815} |
| `chromeTabs` | {'int': 4815} |
| `chromeTabsProbedProfiles` | {'int': 4815} |
| `chromeUtilityPssKb` | {'int': 4815} |
| `desktopPssKb` | {'int': 4815} |
| `hostPssKb` | {'int': 4815} |
| `initMode` | {'str': 4815} |
| `kind` | {'str': 4815} |
| `memAvailableKb` | {'int': 4815} |
| `memTotalKb` | {'int': 4815} |
| `memoryTuning` | {'bool': 4815} |
| `otherPssKb` | {'int': 4815} |
| `processes` | {'int': 4815} |
| `pssFallbackProcesses` | {'int': 4815} |
| `pssShmemKb` | {'int': 4815} |
| `shmemKb` | {'int': 4815} |
| `systemdProcesses` | {'int': 4815} |
| `systemdPssKb` | {'int': 4815} |
| `tmpfsDevShmKb` | {'int': 4815} |
| `tmpfsOtherKb` | {'int': 4815} |
| `tmpfsRunKb` | {'int': 4815} |
| `tmpfsRunUserKb` | {'int': 4815} |
| `tmpfsTailnetKb` | {'int': 4815} |
| `tmpfsTotalUsedKb` | {'int': 4815} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4815} |
| `boundedLogPssKb` | {'int': 4815} |
| `boxNodeOtherPssKb` | {'int': 4815} |
| `boxSystemPssKb` | {'int': 4815} |
| `cookiePersistPssKb` | {'int': 4815} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4815} |
| `desktopOtherPssKb` | {'int': 4815} |
| `egressTunnelPssKb` | {'int': 4815} |
| `execDaemonPrimaryPssKb` | {'int': 4815} |
| `execDaemonWindowProcesses` | {'int': 4815} |
| `execDaemonWindowPssKb` | {'int': 4815} |
| `exitWatchPssKb` | {'int': 4815} |
| `kind` | {'str': 4815} |
| `memoryTuning` | {'bool': 4815} |
| `memoryWatchPssKb` | {'int': 4815} |
| `picomPssKb` | {'int': 4815} |
| `playwrightServerPssKb` | {'int': 4815} |
| `playwrightWorkerPssKb` | {'int': 4815} |
| `sandHostPssKb` | {'int': 4815} |
| `sessionSyncPssKb` | {'int': 4815} |
| `storeFusePssKb` | {'int': 4815} |
| `supervisorPssKb` | {'int': 4815} |
| `systemdJournaldPssKb` | {'int': 4815} |
| `systemdOtherPssKb` | {'int': 4815} |
| `trustAnchorsPssKb` | {'int': 4815} |
| `uaGovernorPssKb` | {'int': 4815} |
| `unrecognizedNodeProcesses` | {'int': 4815} |
| `unrecognizedNodePssKb` | {'int': 4815} |
| `unrecognizedOtherPssKb` | {'int': 4815} |
| `webBotAuthPssKb` | {'int': 4815} |
| `websockifyPssKb` | {'int': 4815} |
| `windowRouterPssKb` | {'int': 4815} |
| `x11vncPssKb` | {'int': 4815} |
| `xfcePanelPssKb` | {'int': 4815} |
| `xfwm4PssKb` | {'int': 4815} |
| `xvfbPssKb` | {'int': 4815} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4815 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
