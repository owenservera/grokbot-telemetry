# sandbox_telemetry_parse — 2027-01-02 14:07:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7835508 lines=11197
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5054 |
| `process_role_sample` | 5054 |
| `store_fuse_start` | 1077 |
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
| `chromeBrowserPssKb` | {'int': 5054} |
| `chromeGpuPssKb` | {'int': 5054} |
| `chromeOtherPssKb` | {'int': 5054} |
| `chromeProcesses` | {'int': 5054} |
| `chromeProfiles` | {'int': 5054} |
| `chromeRendererMaxPssKb` | {'int': 5054} |
| `chromeRendererPssKb` | {'int': 5054} |
| `chromeRenderers` | {'int': 5054} |
| `chromeTabs` | {'int': 5054} |
| `chromeTabsProbedProfiles` | {'int': 5054} |
| `chromeUtilityPssKb` | {'int': 5054} |
| `desktopPssKb` | {'int': 5054} |
| `hostPssKb` | {'int': 5054} |
| `initMode` | {'str': 5054} |
| `kind` | {'str': 5054} |
| `memAvailableKb` | {'int': 5054} |
| `memTotalKb` | {'int': 5054} |
| `memoryTuning` | {'bool': 5054} |
| `otherPssKb` | {'int': 5054} |
| `processes` | {'int': 5054} |
| `pssFallbackProcesses` | {'int': 5054} |
| `pssShmemKb` | {'int': 5054} |
| `shmemKb` | {'int': 5054} |
| `systemdProcesses` | {'int': 5054} |
| `systemdPssKb` | {'int': 5054} |
| `tmpfsDevShmKb` | {'int': 5054} |
| `tmpfsOtherKb` | {'int': 5054} |
| `tmpfsRunKb` | {'int': 5054} |
| `tmpfsRunUserKb` | {'int': 5054} |
| `tmpfsTailnetKb` | {'int': 5054} |
| `tmpfsTotalUsedKb` | {'int': 5054} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5054} |
| `boundedLogPssKb` | {'int': 5054} |
| `boxNodeOtherPssKb` | {'int': 5054} |
| `boxSystemPssKb` | {'int': 5054} |
| `cookiePersistPssKb` | {'int': 5054} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5054} |
| `desktopOtherPssKb` | {'int': 5054} |
| `egressTunnelPssKb` | {'int': 5054} |
| `execDaemonPrimaryPssKb` | {'int': 5054} |
| `execDaemonWindowProcesses` | {'int': 5054} |
| `execDaemonWindowPssKb` | {'int': 5054} |
| `exitWatchPssKb` | {'int': 5054} |
| `kind` | {'str': 5054} |
| `memoryTuning` | {'bool': 5054} |
| `memoryWatchPssKb` | {'int': 5054} |
| `picomPssKb` | {'int': 5054} |
| `playwrightServerPssKb` | {'int': 5054} |
| `playwrightWorkerPssKb` | {'int': 5054} |
| `sandHostPssKb` | {'int': 5054} |
| `sessionSyncPssKb` | {'int': 5054} |
| `storeFusePssKb` | {'int': 5054} |
| `supervisorPssKb` | {'int': 5054} |
| `systemdJournaldPssKb` | {'int': 5054} |
| `systemdOtherPssKb` | {'int': 5054} |
| `trustAnchorsPssKb` | {'int': 5054} |
| `uaGovernorPssKb` | {'int': 5054} |
| `unrecognizedNodeProcesses` | {'int': 5054} |
| `unrecognizedNodePssKb` | {'int': 5054} |
| `unrecognizedOtherPssKb` | {'int': 5054} |
| `webBotAuthPssKb` | {'int': 5054} |
| `websockifyPssKb` | {'int': 5054} |
| `windowRouterPssKb` | {'int': 5054} |
| `x11vncPssKb` | {'int': 5054} |
| `xfcePanelPssKb` | {'int': 5054} |
| `xfwm4PssKb` | {'int': 5054} |
| `xvfbPssKb` | {'int': 5054} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1077} |
| `kind` | {'str': 1077} |
| `source` | {'str': 1077} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5054 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
