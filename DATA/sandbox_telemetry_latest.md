# sandbox_telemetry_parse — 2027-01-02 07:49:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7426085 lines=10611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4790 |
| `process_role_sample` | 4790 |
| `store_fuse_start` | 1019 |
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
| `chromeBrowserPssKb` | {'int': 4790} |
| `chromeGpuPssKb` | {'int': 4790} |
| `chromeOtherPssKb` | {'int': 4790} |
| `chromeProcesses` | {'int': 4790} |
| `chromeProfiles` | {'int': 4790} |
| `chromeRendererMaxPssKb` | {'int': 4790} |
| `chromeRendererPssKb` | {'int': 4790} |
| `chromeRenderers` | {'int': 4790} |
| `chromeTabs` | {'int': 4790} |
| `chromeTabsProbedProfiles` | {'int': 4790} |
| `chromeUtilityPssKb` | {'int': 4790} |
| `desktopPssKb` | {'int': 4790} |
| `hostPssKb` | {'int': 4790} |
| `initMode` | {'str': 4790} |
| `kind` | {'str': 4790} |
| `memAvailableKb` | {'int': 4790} |
| `memTotalKb` | {'int': 4790} |
| `memoryTuning` | {'bool': 4790} |
| `otherPssKb` | {'int': 4790} |
| `processes` | {'int': 4790} |
| `pssFallbackProcesses` | {'int': 4790} |
| `pssShmemKb` | {'int': 4790} |
| `shmemKb` | {'int': 4790} |
| `systemdProcesses` | {'int': 4790} |
| `systemdPssKb` | {'int': 4790} |
| `tmpfsDevShmKb` | {'int': 4790} |
| `tmpfsOtherKb` | {'int': 4790} |
| `tmpfsRunKb` | {'int': 4790} |
| `tmpfsRunUserKb` | {'int': 4790} |
| `tmpfsTailnetKb` | {'int': 4790} |
| `tmpfsTotalUsedKb` | {'int': 4790} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4790} |
| `boundedLogPssKb` | {'int': 4790} |
| `boxNodeOtherPssKb` | {'int': 4790} |
| `boxSystemPssKb` | {'int': 4790} |
| `cookiePersistPssKb` | {'int': 4790} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4790} |
| `desktopOtherPssKb` | {'int': 4790} |
| `egressTunnelPssKb` | {'int': 4790} |
| `execDaemonPrimaryPssKb` | {'int': 4790} |
| `execDaemonWindowProcesses` | {'int': 4790} |
| `execDaemonWindowPssKb` | {'int': 4790} |
| `exitWatchPssKb` | {'int': 4790} |
| `kind` | {'str': 4790} |
| `memoryTuning` | {'bool': 4790} |
| `memoryWatchPssKb` | {'int': 4790} |
| `picomPssKb` | {'int': 4790} |
| `playwrightServerPssKb` | {'int': 4790} |
| `playwrightWorkerPssKb` | {'int': 4790} |
| `sandHostPssKb` | {'int': 4790} |
| `sessionSyncPssKb` | {'int': 4790} |
| `storeFusePssKb` | {'int': 4790} |
| `supervisorPssKb` | {'int': 4790} |
| `systemdJournaldPssKb` | {'int': 4790} |
| `systemdOtherPssKb` | {'int': 4790} |
| `trustAnchorsPssKb` | {'int': 4790} |
| `uaGovernorPssKb` | {'int': 4790} |
| `unrecognizedNodeProcesses` | {'int': 4790} |
| `unrecognizedNodePssKb` | {'int': 4790} |
| `unrecognizedOtherPssKb` | {'int': 4790} |
| `webBotAuthPssKb` | {'int': 4790} |
| `websockifyPssKb` | {'int': 4790} |
| `windowRouterPssKb` | {'int': 4790} |
| `x11vncPssKb` | {'int': 4790} |
| `xfcePanelPssKb` | {'int': 4790} |
| `xfwm4PssKb` | {'int': 4790} |
| `xvfbPssKb` | {'int': 4790} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1019} |
| `kind` | {'str': 1019} |
| `source` | {'str': 1019} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4790 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
