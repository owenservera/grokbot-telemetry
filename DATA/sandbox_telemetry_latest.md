# sandbox_telemetry_parse — 2027-01-02 04:20:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7199601 lines=10287
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4644 |
| `process_role_sample` | 4644 |
| `store_fuse_start` | 987 |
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
| `chromeBrowserPssKb` | {'int': 4644} |
| `chromeGpuPssKb` | {'int': 4644} |
| `chromeOtherPssKb` | {'int': 4644} |
| `chromeProcesses` | {'int': 4644} |
| `chromeProfiles` | {'int': 4644} |
| `chromeRendererMaxPssKb` | {'int': 4644} |
| `chromeRendererPssKb` | {'int': 4644} |
| `chromeRenderers` | {'int': 4644} |
| `chromeTabs` | {'int': 4644} |
| `chromeTabsProbedProfiles` | {'int': 4644} |
| `chromeUtilityPssKb` | {'int': 4644} |
| `desktopPssKb` | {'int': 4644} |
| `hostPssKb` | {'int': 4644} |
| `initMode` | {'str': 4644} |
| `kind` | {'str': 4644} |
| `memAvailableKb` | {'int': 4644} |
| `memTotalKb` | {'int': 4644} |
| `memoryTuning` | {'bool': 4644} |
| `otherPssKb` | {'int': 4644} |
| `processes` | {'int': 4644} |
| `pssFallbackProcesses` | {'int': 4644} |
| `pssShmemKb` | {'int': 4644} |
| `shmemKb` | {'int': 4644} |
| `systemdProcesses` | {'int': 4644} |
| `systemdPssKb` | {'int': 4644} |
| `tmpfsDevShmKb` | {'int': 4644} |
| `tmpfsOtherKb` | {'int': 4644} |
| `tmpfsRunKb` | {'int': 4644} |
| `tmpfsRunUserKb` | {'int': 4644} |
| `tmpfsTailnetKb` | {'int': 4644} |
| `tmpfsTotalUsedKb` | {'int': 4644} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4644} |
| `boundedLogPssKb` | {'int': 4644} |
| `boxNodeOtherPssKb` | {'int': 4644} |
| `boxSystemPssKb` | {'int': 4644} |
| `cookiePersistPssKb` | {'int': 4644} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4644} |
| `desktopOtherPssKb` | {'int': 4644} |
| `egressTunnelPssKb` | {'int': 4644} |
| `execDaemonPrimaryPssKb` | {'int': 4644} |
| `execDaemonWindowProcesses` | {'int': 4644} |
| `execDaemonWindowPssKb` | {'int': 4644} |
| `exitWatchPssKb` | {'int': 4644} |
| `kind` | {'str': 4644} |
| `memoryTuning` | {'bool': 4644} |
| `memoryWatchPssKb` | {'int': 4644} |
| `picomPssKb` | {'int': 4644} |
| `playwrightServerPssKb` | {'int': 4644} |
| `playwrightWorkerPssKb` | {'int': 4644} |
| `sandHostPssKb` | {'int': 4644} |
| `sessionSyncPssKb` | {'int': 4644} |
| `storeFusePssKb` | {'int': 4644} |
| `supervisorPssKb` | {'int': 4644} |
| `systemdJournaldPssKb` | {'int': 4644} |
| `systemdOtherPssKb` | {'int': 4644} |
| `trustAnchorsPssKb` | {'int': 4644} |
| `uaGovernorPssKb` | {'int': 4644} |
| `unrecognizedNodeProcesses` | {'int': 4644} |
| `unrecognizedNodePssKb` | {'int': 4644} |
| `unrecognizedOtherPssKb` | {'int': 4644} |
| `webBotAuthPssKb` | {'int': 4644} |
| `websockifyPssKb` | {'int': 4644} |
| `windowRouterPssKb` | {'int': 4644} |
| `x11vncPssKb` | {'int': 4644} |
| `xfcePanelPssKb` | {'int': 4644} |
| `xfwm4PssKb` | {'int': 4644} |
| `xvfbPssKb` | {'int': 4644} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 987} |
| `kind` | {'str': 987} |
| `source` | {'str': 987} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4644 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
