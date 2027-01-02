# sandbox_telemetry_parse — 2027-01-02 13:00:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7771735 lines=11104
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5013 |
| `process_role_sample` | 5013 |
| `store_fuse_start` | 1066 |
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
| `chromeBrowserPssKb` | {'int': 5013} |
| `chromeGpuPssKb` | {'int': 5013} |
| `chromeOtherPssKb` | {'int': 5013} |
| `chromeProcesses` | {'int': 5013} |
| `chromeProfiles` | {'int': 5013} |
| `chromeRendererMaxPssKb` | {'int': 5013} |
| `chromeRendererPssKb` | {'int': 5013} |
| `chromeRenderers` | {'int': 5013} |
| `chromeTabs` | {'int': 5013} |
| `chromeTabsProbedProfiles` | {'int': 5013} |
| `chromeUtilityPssKb` | {'int': 5013} |
| `desktopPssKb` | {'int': 5013} |
| `hostPssKb` | {'int': 5013} |
| `initMode` | {'str': 5013} |
| `kind` | {'str': 5013} |
| `memAvailableKb` | {'int': 5013} |
| `memTotalKb` | {'int': 5013} |
| `memoryTuning` | {'bool': 5013} |
| `otherPssKb` | {'int': 5013} |
| `processes` | {'int': 5013} |
| `pssFallbackProcesses` | {'int': 5013} |
| `pssShmemKb` | {'int': 5013} |
| `shmemKb` | {'int': 5013} |
| `systemdProcesses` | {'int': 5013} |
| `systemdPssKb` | {'int': 5013} |
| `tmpfsDevShmKb` | {'int': 5013} |
| `tmpfsOtherKb` | {'int': 5013} |
| `tmpfsRunKb` | {'int': 5013} |
| `tmpfsRunUserKb` | {'int': 5013} |
| `tmpfsTailnetKb` | {'int': 5013} |
| `tmpfsTotalUsedKb` | {'int': 5013} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5013} |
| `boundedLogPssKb` | {'int': 5013} |
| `boxNodeOtherPssKb` | {'int': 5013} |
| `boxSystemPssKb` | {'int': 5013} |
| `cookiePersistPssKb` | {'int': 5013} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5013} |
| `desktopOtherPssKb` | {'int': 5013} |
| `egressTunnelPssKb` | {'int': 5013} |
| `execDaemonPrimaryPssKb` | {'int': 5013} |
| `execDaemonWindowProcesses` | {'int': 5013} |
| `execDaemonWindowPssKb` | {'int': 5013} |
| `exitWatchPssKb` | {'int': 5013} |
| `kind` | {'str': 5013} |
| `memoryTuning` | {'bool': 5013} |
| `memoryWatchPssKb` | {'int': 5013} |
| `picomPssKb` | {'int': 5013} |
| `playwrightServerPssKb` | {'int': 5013} |
| `playwrightWorkerPssKb` | {'int': 5013} |
| `sandHostPssKb` | {'int': 5013} |
| `sessionSyncPssKb` | {'int': 5013} |
| `storeFusePssKb` | {'int': 5013} |
| `supervisorPssKb` | {'int': 5013} |
| `systemdJournaldPssKb` | {'int': 5013} |
| `systemdOtherPssKb` | {'int': 5013} |
| `trustAnchorsPssKb` | {'int': 5013} |
| `uaGovernorPssKb` | {'int': 5013} |
| `unrecognizedNodeProcesses` | {'int': 5013} |
| `unrecognizedNodePssKb` | {'int': 5013} |
| `unrecognizedOtherPssKb` | {'int': 5013} |
| `webBotAuthPssKb` | {'int': 5013} |
| `websockifyPssKb` | {'int': 5013} |
| `windowRouterPssKb` | {'int': 5013} |
| `x11vncPssKb` | {'int': 5013} |
| `xfcePanelPssKb` | {'int': 5013} |
| `xfwm4PssKb` | {'int': 5013} |
| `xvfbPssKb` | {'int': 5013} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1066} |
| `kind` | {'str': 1066} |
| `source` | {'str': 1066} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5013 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
