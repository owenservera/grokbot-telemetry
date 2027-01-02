# sandbox_telemetry_parse — 2027-01-02 10:32:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7607203 lines=10867
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4907 |
| `process_role_sample` | 4907 |
| `store_fuse_start` | 1041 |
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
| `chromeBrowserPssKb` | {'int': 4907} |
| `chromeGpuPssKb` | {'int': 4907} |
| `chromeOtherPssKb` | {'int': 4907} |
| `chromeProcesses` | {'int': 4907} |
| `chromeProfiles` | {'int': 4907} |
| `chromeRendererMaxPssKb` | {'int': 4907} |
| `chromeRendererPssKb` | {'int': 4907} |
| `chromeRenderers` | {'int': 4907} |
| `chromeTabs` | {'int': 4907} |
| `chromeTabsProbedProfiles` | {'int': 4907} |
| `chromeUtilityPssKb` | {'int': 4907} |
| `desktopPssKb` | {'int': 4907} |
| `hostPssKb` | {'int': 4907} |
| `initMode` | {'str': 4907} |
| `kind` | {'str': 4907} |
| `memAvailableKb` | {'int': 4907} |
| `memTotalKb` | {'int': 4907} |
| `memoryTuning` | {'bool': 4907} |
| `otherPssKb` | {'int': 4907} |
| `processes` | {'int': 4907} |
| `pssFallbackProcesses` | {'int': 4907} |
| `pssShmemKb` | {'int': 4907} |
| `shmemKb` | {'int': 4907} |
| `systemdProcesses` | {'int': 4907} |
| `systemdPssKb` | {'int': 4907} |
| `tmpfsDevShmKb` | {'int': 4907} |
| `tmpfsOtherKb` | {'int': 4907} |
| `tmpfsRunKb` | {'int': 4907} |
| `tmpfsRunUserKb` | {'int': 4907} |
| `tmpfsTailnetKb` | {'int': 4907} |
| `tmpfsTotalUsedKb` | {'int': 4907} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4907} |
| `boundedLogPssKb` | {'int': 4907} |
| `boxNodeOtherPssKb` | {'int': 4907} |
| `boxSystemPssKb` | {'int': 4907} |
| `cookiePersistPssKb` | {'int': 4907} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4907} |
| `desktopOtherPssKb` | {'int': 4907} |
| `egressTunnelPssKb` | {'int': 4907} |
| `execDaemonPrimaryPssKb` | {'int': 4907} |
| `execDaemonWindowProcesses` | {'int': 4907} |
| `execDaemonWindowPssKb` | {'int': 4907} |
| `exitWatchPssKb` | {'int': 4907} |
| `kind` | {'str': 4907} |
| `memoryTuning` | {'bool': 4907} |
| `memoryWatchPssKb` | {'int': 4907} |
| `picomPssKb` | {'int': 4907} |
| `playwrightServerPssKb` | {'int': 4907} |
| `playwrightWorkerPssKb` | {'int': 4907} |
| `sandHostPssKb` | {'int': 4907} |
| `sessionSyncPssKb` | {'int': 4907} |
| `storeFusePssKb` | {'int': 4907} |
| `supervisorPssKb` | {'int': 4907} |
| `systemdJournaldPssKb` | {'int': 4907} |
| `systemdOtherPssKb` | {'int': 4907} |
| `trustAnchorsPssKb` | {'int': 4907} |
| `uaGovernorPssKb` | {'int': 4907} |
| `unrecognizedNodeProcesses` | {'int': 4907} |
| `unrecognizedNodePssKb` | {'int': 4907} |
| `unrecognizedOtherPssKb` | {'int': 4907} |
| `webBotAuthPssKb` | {'int': 4907} |
| `websockifyPssKb` | {'int': 4907} |
| `windowRouterPssKb` | {'int': 4907} |
| `x11vncPssKb` | {'int': 4907} |
| `xfcePanelPssKb` | {'int': 4907} |
| `xfwm4PssKb` | {'int': 4907} |
| `xvfbPssKb` | {'int': 4907} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1041} |
| `kind` | {'str': 1041} |
| `source` | {'str': 1041} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4907 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
