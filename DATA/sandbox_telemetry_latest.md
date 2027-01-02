# sandbox_telemetry_parse — 2027-01-02 02:03:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7056813 lines=10081
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4552 |
| `process_role_sample` | 4552 |
| `store_fuse_start` | 965 |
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
| `chromeBrowserPssKb` | {'int': 4552} |
| `chromeGpuPssKb` | {'int': 4552} |
| `chromeOtherPssKb` | {'int': 4552} |
| `chromeProcesses` | {'int': 4552} |
| `chromeProfiles` | {'int': 4552} |
| `chromeRendererMaxPssKb` | {'int': 4552} |
| `chromeRendererPssKb` | {'int': 4552} |
| `chromeRenderers` | {'int': 4552} |
| `chromeTabs` | {'int': 4552} |
| `chromeTabsProbedProfiles` | {'int': 4552} |
| `chromeUtilityPssKb` | {'int': 4552} |
| `desktopPssKb` | {'int': 4552} |
| `hostPssKb` | {'int': 4552} |
| `initMode` | {'str': 4552} |
| `kind` | {'str': 4552} |
| `memAvailableKb` | {'int': 4552} |
| `memTotalKb` | {'int': 4552} |
| `memoryTuning` | {'bool': 4552} |
| `otherPssKb` | {'int': 4552} |
| `processes` | {'int': 4552} |
| `pssFallbackProcesses` | {'int': 4552} |
| `pssShmemKb` | {'int': 4552} |
| `shmemKb` | {'int': 4552} |
| `systemdProcesses` | {'int': 4552} |
| `systemdPssKb` | {'int': 4552} |
| `tmpfsDevShmKb` | {'int': 4552} |
| `tmpfsOtherKb` | {'int': 4552} |
| `tmpfsRunKb` | {'int': 4552} |
| `tmpfsRunUserKb` | {'int': 4552} |
| `tmpfsTailnetKb` | {'int': 4552} |
| `tmpfsTotalUsedKb` | {'int': 4552} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4552} |
| `boundedLogPssKb` | {'int': 4552} |
| `boxNodeOtherPssKb` | {'int': 4552} |
| `boxSystemPssKb` | {'int': 4552} |
| `cookiePersistPssKb` | {'int': 4552} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4552} |
| `desktopOtherPssKb` | {'int': 4552} |
| `egressTunnelPssKb` | {'int': 4552} |
| `execDaemonPrimaryPssKb` | {'int': 4552} |
| `execDaemonWindowProcesses` | {'int': 4552} |
| `execDaemonWindowPssKb` | {'int': 4552} |
| `exitWatchPssKb` | {'int': 4552} |
| `kind` | {'str': 4552} |
| `memoryTuning` | {'bool': 4552} |
| `memoryWatchPssKb` | {'int': 4552} |
| `picomPssKb` | {'int': 4552} |
| `playwrightServerPssKb` | {'int': 4552} |
| `playwrightWorkerPssKb` | {'int': 4552} |
| `sandHostPssKb` | {'int': 4552} |
| `sessionSyncPssKb` | {'int': 4552} |
| `storeFusePssKb` | {'int': 4552} |
| `supervisorPssKb` | {'int': 4552} |
| `systemdJournaldPssKb` | {'int': 4552} |
| `systemdOtherPssKb` | {'int': 4552} |
| `trustAnchorsPssKb` | {'int': 4552} |
| `uaGovernorPssKb` | {'int': 4552} |
| `unrecognizedNodeProcesses` | {'int': 4552} |
| `unrecognizedNodePssKb` | {'int': 4552} |
| `unrecognizedOtherPssKb` | {'int': 4552} |
| `webBotAuthPssKb` | {'int': 4552} |
| `websockifyPssKb` | {'int': 4552} |
| `windowRouterPssKb` | {'int': 4552} |
| `x11vncPssKb` | {'int': 4552} |
| `xfcePanelPssKb` | {'int': 4552} |
| `xfwm4PssKb` | {'int': 4552} |
| `xvfbPssKb` | {'int': 4552} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4552 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
