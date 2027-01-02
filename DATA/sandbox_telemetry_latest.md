# sandbox_telemetry_parse — 2027-01-02 12:13:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7723405 lines=11032
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4982 |
| `process_role_sample` | 4982 |
| `store_fuse_start` | 1056 |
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
| `chromeBrowserPssKb` | {'int': 4982} |
| `chromeGpuPssKb` | {'int': 4982} |
| `chromeOtherPssKb` | {'int': 4982} |
| `chromeProcesses` | {'int': 4982} |
| `chromeProfiles` | {'int': 4982} |
| `chromeRendererMaxPssKb` | {'int': 4982} |
| `chromeRendererPssKb` | {'int': 4982} |
| `chromeRenderers` | {'int': 4982} |
| `chromeTabs` | {'int': 4982} |
| `chromeTabsProbedProfiles` | {'int': 4982} |
| `chromeUtilityPssKb` | {'int': 4982} |
| `desktopPssKb` | {'int': 4982} |
| `hostPssKb` | {'int': 4982} |
| `initMode` | {'str': 4982} |
| `kind` | {'str': 4982} |
| `memAvailableKb` | {'int': 4982} |
| `memTotalKb` | {'int': 4982} |
| `memoryTuning` | {'bool': 4982} |
| `otherPssKb` | {'int': 4982} |
| `processes` | {'int': 4982} |
| `pssFallbackProcesses` | {'int': 4982} |
| `pssShmemKb` | {'int': 4982} |
| `shmemKb` | {'int': 4982} |
| `systemdProcesses` | {'int': 4982} |
| `systemdPssKb` | {'int': 4982} |
| `tmpfsDevShmKb` | {'int': 4982} |
| `tmpfsOtherKb` | {'int': 4982} |
| `tmpfsRunKb` | {'int': 4982} |
| `tmpfsRunUserKb` | {'int': 4982} |
| `tmpfsTailnetKb` | {'int': 4982} |
| `tmpfsTotalUsedKb` | {'int': 4982} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4982} |
| `boundedLogPssKb` | {'int': 4982} |
| `boxNodeOtherPssKb` | {'int': 4982} |
| `boxSystemPssKb` | {'int': 4982} |
| `cookiePersistPssKb` | {'int': 4982} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4982} |
| `desktopOtherPssKb` | {'int': 4982} |
| `egressTunnelPssKb` | {'int': 4982} |
| `execDaemonPrimaryPssKb` | {'int': 4982} |
| `execDaemonWindowProcesses` | {'int': 4982} |
| `execDaemonWindowPssKb` | {'int': 4982} |
| `exitWatchPssKb` | {'int': 4982} |
| `kind` | {'str': 4982} |
| `memoryTuning` | {'bool': 4982} |
| `memoryWatchPssKb` | {'int': 4982} |
| `picomPssKb` | {'int': 4982} |
| `playwrightServerPssKb` | {'int': 4982} |
| `playwrightWorkerPssKb` | {'int': 4982} |
| `sandHostPssKb` | {'int': 4982} |
| `sessionSyncPssKb` | {'int': 4982} |
| `storeFusePssKb` | {'int': 4982} |
| `supervisorPssKb` | {'int': 4982} |
| `systemdJournaldPssKb` | {'int': 4982} |
| `systemdOtherPssKb` | {'int': 4982} |
| `trustAnchorsPssKb` | {'int': 4982} |
| `uaGovernorPssKb` | {'int': 4982} |
| `unrecognizedNodeProcesses` | {'int': 4982} |
| `unrecognizedNodePssKb` | {'int': 4982} |
| `unrecognizedOtherPssKb` | {'int': 4982} |
| `webBotAuthPssKb` | {'int': 4982} |
| `websockifyPssKb` | {'int': 4982} |
| `windowRouterPssKb` | {'int': 4982} |
| `x11vncPssKb` | {'int': 4982} |
| `xfcePanelPssKb` | {'int': 4982} |
| `xfwm4PssKb` | {'int': 4982} |
| `xvfbPssKb` | {'int': 4982} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1056} |
| `kind` | {'str': 1056} |
| `source` | {'str': 1056} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4982 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
