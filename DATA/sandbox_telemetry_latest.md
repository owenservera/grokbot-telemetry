# sandbox_telemetry_parse — 2027-01-01 22:00:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6792005 lines=9706
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4381 |
| `process_role_sample` | 4381 |
| `store_fuse_start` | 932 |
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
| `chromeBrowserPssKb` | {'int': 4381} |
| `chromeGpuPssKb` | {'int': 4381} |
| `chromeOtherPssKb` | {'int': 4381} |
| `chromeProcesses` | {'int': 4381} |
| `chromeProfiles` | {'int': 4381} |
| `chromeRendererMaxPssKb` | {'int': 4381} |
| `chromeRendererPssKb` | {'int': 4381} |
| `chromeRenderers` | {'int': 4381} |
| `chromeTabs` | {'int': 4381} |
| `chromeTabsProbedProfiles` | {'int': 4381} |
| `chromeUtilityPssKb` | {'int': 4381} |
| `desktopPssKb` | {'int': 4381} |
| `hostPssKb` | {'int': 4381} |
| `initMode` | {'str': 4381} |
| `kind` | {'str': 4381} |
| `memAvailableKb` | {'int': 4381} |
| `memTotalKb` | {'int': 4381} |
| `memoryTuning` | {'bool': 4381} |
| `otherPssKb` | {'int': 4381} |
| `processes` | {'int': 4381} |
| `pssFallbackProcesses` | {'int': 4381} |
| `pssShmemKb` | {'int': 4381} |
| `shmemKb` | {'int': 4381} |
| `systemdProcesses` | {'int': 4381} |
| `systemdPssKb` | {'int': 4381} |
| `tmpfsDevShmKb` | {'int': 4381} |
| `tmpfsOtherKb` | {'int': 4381} |
| `tmpfsRunKb` | {'int': 4381} |
| `tmpfsRunUserKb` | {'int': 4381} |
| `tmpfsTailnetKb` | {'int': 4381} |
| `tmpfsTotalUsedKb` | {'int': 4381} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4381} |
| `boundedLogPssKb` | {'int': 4381} |
| `boxNodeOtherPssKb` | {'int': 4381} |
| `boxSystemPssKb` | {'int': 4381} |
| `cookiePersistPssKb` | {'int': 4381} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4381} |
| `desktopOtherPssKb` | {'int': 4381} |
| `egressTunnelPssKb` | {'int': 4381} |
| `execDaemonPrimaryPssKb` | {'int': 4381} |
| `execDaemonWindowProcesses` | {'int': 4381} |
| `execDaemonWindowPssKb` | {'int': 4381} |
| `exitWatchPssKb` | {'int': 4381} |
| `kind` | {'str': 4381} |
| `memoryTuning` | {'bool': 4381} |
| `memoryWatchPssKb` | {'int': 4381} |
| `picomPssKb` | {'int': 4381} |
| `playwrightServerPssKb` | {'int': 4381} |
| `playwrightWorkerPssKb` | {'int': 4381} |
| `sandHostPssKb` | {'int': 4381} |
| `sessionSyncPssKb` | {'int': 4381} |
| `storeFusePssKb` | {'int': 4381} |
| `supervisorPssKb` | {'int': 4381} |
| `systemdJournaldPssKb` | {'int': 4381} |
| `systemdOtherPssKb` | {'int': 4381} |
| `trustAnchorsPssKb` | {'int': 4381} |
| `uaGovernorPssKb` | {'int': 4381} |
| `unrecognizedNodeProcesses` | {'int': 4381} |
| `unrecognizedNodePssKb` | {'int': 4381} |
| `unrecognizedOtherPssKb` | {'int': 4381} |
| `webBotAuthPssKb` | {'int': 4381} |
| `websockifyPssKb` | {'int': 4381} |
| `windowRouterPssKb` | {'int': 4381} |
| `x11vncPssKb` | {'int': 4381} |
| `xfcePanelPssKb` | {'int': 4381} |
| `xfwm4PssKb` | {'int': 4381} |
| `xvfbPssKb` | {'int': 4381} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 932} |
| `kind` | {'str': 932} |
| `source` | {'str': 932} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4381 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
