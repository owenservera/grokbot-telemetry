# sandbox_telemetry_parse — 2027-01-02 12:09:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7715740 lines=11022
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4977 |
| `process_role_sample` | 4977 |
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
| `chromeBrowserPssKb` | {'int': 4977} |
| `chromeGpuPssKb` | {'int': 4977} |
| `chromeOtherPssKb` | {'int': 4977} |
| `chromeProcesses` | {'int': 4977} |
| `chromeProfiles` | {'int': 4977} |
| `chromeRendererMaxPssKb` | {'int': 4977} |
| `chromeRendererPssKb` | {'int': 4977} |
| `chromeRenderers` | {'int': 4977} |
| `chromeTabs` | {'int': 4977} |
| `chromeTabsProbedProfiles` | {'int': 4977} |
| `chromeUtilityPssKb` | {'int': 4977} |
| `desktopPssKb` | {'int': 4977} |
| `hostPssKb` | {'int': 4977} |
| `initMode` | {'str': 4977} |
| `kind` | {'str': 4977} |
| `memAvailableKb` | {'int': 4977} |
| `memTotalKb` | {'int': 4977} |
| `memoryTuning` | {'bool': 4977} |
| `otherPssKb` | {'int': 4977} |
| `processes` | {'int': 4977} |
| `pssFallbackProcesses` | {'int': 4977} |
| `pssShmemKb` | {'int': 4977} |
| `shmemKb` | {'int': 4977} |
| `systemdProcesses` | {'int': 4977} |
| `systemdPssKb` | {'int': 4977} |
| `tmpfsDevShmKb` | {'int': 4977} |
| `tmpfsOtherKb` | {'int': 4977} |
| `tmpfsRunKb` | {'int': 4977} |
| `tmpfsRunUserKb` | {'int': 4977} |
| `tmpfsTailnetKb` | {'int': 4977} |
| `tmpfsTotalUsedKb` | {'int': 4977} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4977} |
| `boundedLogPssKb` | {'int': 4977} |
| `boxNodeOtherPssKb` | {'int': 4977} |
| `boxSystemPssKb` | {'int': 4977} |
| `cookiePersistPssKb` | {'int': 4977} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4977} |
| `desktopOtherPssKb` | {'int': 4977} |
| `egressTunnelPssKb` | {'int': 4977} |
| `execDaemonPrimaryPssKb` | {'int': 4977} |
| `execDaemonWindowProcesses` | {'int': 4977} |
| `execDaemonWindowPssKb` | {'int': 4977} |
| `exitWatchPssKb` | {'int': 4977} |
| `kind` | {'str': 4977} |
| `memoryTuning` | {'bool': 4977} |
| `memoryWatchPssKb` | {'int': 4977} |
| `picomPssKb` | {'int': 4977} |
| `playwrightServerPssKb` | {'int': 4977} |
| `playwrightWorkerPssKb` | {'int': 4977} |
| `sandHostPssKb` | {'int': 4977} |
| `sessionSyncPssKb` | {'int': 4977} |
| `storeFusePssKb` | {'int': 4977} |
| `supervisorPssKb` | {'int': 4977} |
| `systemdJournaldPssKb` | {'int': 4977} |
| `systemdOtherPssKb` | {'int': 4977} |
| `trustAnchorsPssKb` | {'int': 4977} |
| `uaGovernorPssKb` | {'int': 4977} |
| `unrecognizedNodeProcesses` | {'int': 4977} |
| `unrecognizedNodePssKb` | {'int': 4977} |
| `unrecognizedOtherPssKb` | {'int': 4977} |
| `webBotAuthPssKb` | {'int': 4977} |
| `websockifyPssKb` | {'int': 4977} |
| `windowRouterPssKb` | {'int': 4977} |
| `x11vncPssKb` | {'int': 4977} |
| `xfcePanelPssKb` | {'int': 4977} |
| `xfwm4PssKb` | {'int': 4977} |
| `xvfbPssKb` | {'int': 4977} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1056} |
| `kind` | {'str': 1056} |
| `source` | {'str': 1056} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4977 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
