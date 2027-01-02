# sandbox_telemetry_parse — 2027-01-02 06:50:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7370232 lines=10531
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4754 |
| `process_role_sample` | 4754 |
| `store_fuse_start` | 1011 |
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
| `chromeBrowserPssKb` | {'int': 4754} |
| `chromeGpuPssKb` | {'int': 4754} |
| `chromeOtherPssKb` | {'int': 4754} |
| `chromeProcesses` | {'int': 4754} |
| `chromeProfiles` | {'int': 4754} |
| `chromeRendererMaxPssKb` | {'int': 4754} |
| `chromeRendererPssKb` | {'int': 4754} |
| `chromeRenderers` | {'int': 4754} |
| `chromeTabs` | {'int': 4754} |
| `chromeTabsProbedProfiles` | {'int': 4754} |
| `chromeUtilityPssKb` | {'int': 4754} |
| `desktopPssKb` | {'int': 4754} |
| `hostPssKb` | {'int': 4754} |
| `initMode` | {'str': 4754} |
| `kind` | {'str': 4754} |
| `memAvailableKb` | {'int': 4754} |
| `memTotalKb` | {'int': 4754} |
| `memoryTuning` | {'bool': 4754} |
| `otherPssKb` | {'int': 4754} |
| `processes` | {'int': 4754} |
| `pssFallbackProcesses` | {'int': 4754} |
| `pssShmemKb` | {'int': 4754} |
| `shmemKb` | {'int': 4754} |
| `systemdProcesses` | {'int': 4754} |
| `systemdPssKb` | {'int': 4754} |
| `tmpfsDevShmKb` | {'int': 4754} |
| `tmpfsOtherKb` | {'int': 4754} |
| `tmpfsRunKb` | {'int': 4754} |
| `tmpfsRunUserKb` | {'int': 4754} |
| `tmpfsTailnetKb` | {'int': 4754} |
| `tmpfsTotalUsedKb` | {'int': 4754} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4754} |
| `boundedLogPssKb` | {'int': 4754} |
| `boxNodeOtherPssKb` | {'int': 4754} |
| `boxSystemPssKb` | {'int': 4754} |
| `cookiePersistPssKb` | {'int': 4754} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4754} |
| `desktopOtherPssKb` | {'int': 4754} |
| `egressTunnelPssKb` | {'int': 4754} |
| `execDaemonPrimaryPssKb` | {'int': 4754} |
| `execDaemonWindowProcesses` | {'int': 4754} |
| `execDaemonWindowPssKb` | {'int': 4754} |
| `exitWatchPssKb` | {'int': 4754} |
| `kind` | {'str': 4754} |
| `memoryTuning` | {'bool': 4754} |
| `memoryWatchPssKb` | {'int': 4754} |
| `picomPssKb` | {'int': 4754} |
| `playwrightServerPssKb` | {'int': 4754} |
| `playwrightWorkerPssKb` | {'int': 4754} |
| `sandHostPssKb` | {'int': 4754} |
| `sessionSyncPssKb` | {'int': 4754} |
| `storeFusePssKb` | {'int': 4754} |
| `supervisorPssKb` | {'int': 4754} |
| `systemdJournaldPssKb` | {'int': 4754} |
| `systemdOtherPssKb` | {'int': 4754} |
| `trustAnchorsPssKb` | {'int': 4754} |
| `uaGovernorPssKb` | {'int': 4754} |
| `unrecognizedNodeProcesses` | {'int': 4754} |
| `unrecognizedNodePssKb` | {'int': 4754} |
| `unrecognizedOtherPssKb` | {'int': 4754} |
| `webBotAuthPssKb` | {'int': 4754} |
| `websockifyPssKb` | {'int': 4754} |
| `windowRouterPssKb` | {'int': 4754} |
| `x11vncPssKb` | {'int': 4754} |
| `xfcePanelPssKb` | {'int': 4754} |
| `xfwm4PssKb` | {'int': 4754} |
| `xvfbPssKb` | {'int': 4754} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1011} |
| `kind` | {'str': 1011} |
| `source` | {'str': 1011} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4754 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
