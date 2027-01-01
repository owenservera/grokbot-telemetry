# sandbox_telemetry_parse — 2027-01-01 21:38:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6773287 lines=9678
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4369 |
| `process_role_sample` | 4369 |
| `store_fuse_start` | 928 |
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
| `chromeBrowserPssKb` | {'int': 4369} |
| `chromeGpuPssKb` | {'int': 4369} |
| `chromeOtherPssKb` | {'int': 4369} |
| `chromeProcesses` | {'int': 4369} |
| `chromeProfiles` | {'int': 4369} |
| `chromeRendererMaxPssKb` | {'int': 4369} |
| `chromeRendererPssKb` | {'int': 4369} |
| `chromeRenderers` | {'int': 4369} |
| `chromeTabs` | {'int': 4369} |
| `chromeTabsProbedProfiles` | {'int': 4369} |
| `chromeUtilityPssKb` | {'int': 4369} |
| `desktopPssKb` | {'int': 4369} |
| `hostPssKb` | {'int': 4369} |
| `initMode` | {'str': 4369} |
| `kind` | {'str': 4369} |
| `memAvailableKb` | {'int': 4369} |
| `memTotalKb` | {'int': 4369} |
| `memoryTuning` | {'bool': 4369} |
| `otherPssKb` | {'int': 4369} |
| `processes` | {'int': 4369} |
| `pssFallbackProcesses` | {'int': 4369} |
| `pssShmemKb` | {'int': 4369} |
| `shmemKb` | {'int': 4369} |
| `systemdProcesses` | {'int': 4369} |
| `systemdPssKb` | {'int': 4369} |
| `tmpfsDevShmKb` | {'int': 4369} |
| `tmpfsOtherKb` | {'int': 4369} |
| `tmpfsRunKb` | {'int': 4369} |
| `tmpfsRunUserKb` | {'int': 4369} |
| `tmpfsTailnetKb` | {'int': 4369} |
| `tmpfsTotalUsedKb` | {'int': 4369} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4369} |
| `boundedLogPssKb` | {'int': 4369} |
| `boxNodeOtherPssKb` | {'int': 4369} |
| `boxSystemPssKb` | {'int': 4369} |
| `cookiePersistPssKb` | {'int': 4369} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4369} |
| `desktopOtherPssKb` | {'int': 4369} |
| `egressTunnelPssKb` | {'int': 4369} |
| `execDaemonPrimaryPssKb` | {'int': 4369} |
| `execDaemonWindowProcesses` | {'int': 4369} |
| `execDaemonWindowPssKb` | {'int': 4369} |
| `exitWatchPssKb` | {'int': 4369} |
| `kind` | {'str': 4369} |
| `memoryTuning` | {'bool': 4369} |
| `memoryWatchPssKb` | {'int': 4369} |
| `picomPssKb` | {'int': 4369} |
| `playwrightServerPssKb` | {'int': 4369} |
| `playwrightWorkerPssKb` | {'int': 4369} |
| `sandHostPssKb` | {'int': 4369} |
| `sessionSyncPssKb` | {'int': 4369} |
| `storeFusePssKb` | {'int': 4369} |
| `supervisorPssKb` | {'int': 4369} |
| `systemdJournaldPssKb` | {'int': 4369} |
| `systemdOtherPssKb` | {'int': 4369} |
| `trustAnchorsPssKb` | {'int': 4369} |
| `uaGovernorPssKb` | {'int': 4369} |
| `unrecognizedNodeProcesses` | {'int': 4369} |
| `unrecognizedNodePssKb` | {'int': 4369} |
| `unrecognizedOtherPssKb` | {'int': 4369} |
| `webBotAuthPssKb` | {'int': 4369} |
| `websockifyPssKb` | {'int': 4369} |
| `windowRouterPssKb` | {'int': 4369} |
| `x11vncPssKb` | {'int': 4369} |
| `xfcePanelPssKb` | {'int': 4369} |
| `xfwm4PssKb` | {'int': 4369} |
| `xvfbPssKb` | {'int': 4369} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 928} |
| `kind` | {'str': 928} |
| `source` | {'str': 928} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4369 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
