# sandbox_telemetry_parse — 2027-01-02 03:51:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7168545 lines=10242
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4624 |
| `process_role_sample` | 4624 |
| `store_fuse_start` | 982 |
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
| `chromeBrowserPssKb` | {'int': 4624} |
| `chromeGpuPssKb` | {'int': 4624} |
| `chromeOtherPssKb` | {'int': 4624} |
| `chromeProcesses` | {'int': 4624} |
| `chromeProfiles` | {'int': 4624} |
| `chromeRendererMaxPssKb` | {'int': 4624} |
| `chromeRendererPssKb` | {'int': 4624} |
| `chromeRenderers` | {'int': 4624} |
| `chromeTabs` | {'int': 4624} |
| `chromeTabsProbedProfiles` | {'int': 4624} |
| `chromeUtilityPssKb` | {'int': 4624} |
| `desktopPssKb` | {'int': 4624} |
| `hostPssKb` | {'int': 4624} |
| `initMode` | {'str': 4624} |
| `kind` | {'str': 4624} |
| `memAvailableKb` | {'int': 4624} |
| `memTotalKb` | {'int': 4624} |
| `memoryTuning` | {'bool': 4624} |
| `otherPssKb` | {'int': 4624} |
| `processes` | {'int': 4624} |
| `pssFallbackProcesses` | {'int': 4624} |
| `pssShmemKb` | {'int': 4624} |
| `shmemKb` | {'int': 4624} |
| `systemdProcesses` | {'int': 4624} |
| `systemdPssKb` | {'int': 4624} |
| `tmpfsDevShmKb` | {'int': 4624} |
| `tmpfsOtherKb` | {'int': 4624} |
| `tmpfsRunKb` | {'int': 4624} |
| `tmpfsRunUserKb` | {'int': 4624} |
| `tmpfsTailnetKb` | {'int': 4624} |
| `tmpfsTotalUsedKb` | {'int': 4624} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4624} |
| `boundedLogPssKb` | {'int': 4624} |
| `boxNodeOtherPssKb` | {'int': 4624} |
| `boxSystemPssKb` | {'int': 4624} |
| `cookiePersistPssKb` | {'int': 4624} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4624} |
| `desktopOtherPssKb` | {'int': 4624} |
| `egressTunnelPssKb` | {'int': 4624} |
| `execDaemonPrimaryPssKb` | {'int': 4624} |
| `execDaemonWindowProcesses` | {'int': 4624} |
| `execDaemonWindowPssKb` | {'int': 4624} |
| `exitWatchPssKb` | {'int': 4624} |
| `kind` | {'str': 4624} |
| `memoryTuning` | {'bool': 4624} |
| `memoryWatchPssKb` | {'int': 4624} |
| `picomPssKb` | {'int': 4624} |
| `playwrightServerPssKb` | {'int': 4624} |
| `playwrightWorkerPssKb` | {'int': 4624} |
| `sandHostPssKb` | {'int': 4624} |
| `sessionSyncPssKb` | {'int': 4624} |
| `storeFusePssKb` | {'int': 4624} |
| `supervisorPssKb` | {'int': 4624} |
| `systemdJournaldPssKb` | {'int': 4624} |
| `systemdOtherPssKb` | {'int': 4624} |
| `trustAnchorsPssKb` | {'int': 4624} |
| `uaGovernorPssKb` | {'int': 4624} |
| `unrecognizedNodeProcesses` | {'int': 4624} |
| `unrecognizedNodePssKb` | {'int': 4624} |
| `unrecognizedOtherPssKb` | {'int': 4624} |
| `webBotAuthPssKb` | {'int': 4624} |
| `websockifyPssKb` | {'int': 4624} |
| `windowRouterPssKb` | {'int': 4624} |
| `x11vncPssKb` | {'int': 4624} |
| `xfcePanelPssKb` | {'int': 4624} |
| `xfwm4PssKb` | {'int': 4624} |
| `xvfbPssKb` | {'int': 4624} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 982} |
| `kind` | {'str': 982} |
| `source` | {'str': 982} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4624 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
