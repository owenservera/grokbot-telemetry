# sandbox_telemetry_parse — 2027-01-02 10:15:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7585569 lines=10837
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4893 |
| `process_role_sample` | 4893 |
| `store_fuse_start` | 1039 |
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
| `chromeBrowserPssKb` | {'int': 4893} |
| `chromeGpuPssKb` | {'int': 4893} |
| `chromeOtherPssKb` | {'int': 4893} |
| `chromeProcesses` | {'int': 4893} |
| `chromeProfiles` | {'int': 4893} |
| `chromeRendererMaxPssKb` | {'int': 4893} |
| `chromeRendererPssKb` | {'int': 4893} |
| `chromeRenderers` | {'int': 4893} |
| `chromeTabs` | {'int': 4893} |
| `chromeTabsProbedProfiles` | {'int': 4893} |
| `chromeUtilityPssKb` | {'int': 4893} |
| `desktopPssKb` | {'int': 4893} |
| `hostPssKb` | {'int': 4893} |
| `initMode` | {'str': 4893} |
| `kind` | {'str': 4893} |
| `memAvailableKb` | {'int': 4893} |
| `memTotalKb` | {'int': 4893} |
| `memoryTuning` | {'bool': 4893} |
| `otherPssKb` | {'int': 4893} |
| `processes` | {'int': 4893} |
| `pssFallbackProcesses` | {'int': 4893} |
| `pssShmemKb` | {'int': 4893} |
| `shmemKb` | {'int': 4893} |
| `systemdProcesses` | {'int': 4893} |
| `systemdPssKb` | {'int': 4893} |
| `tmpfsDevShmKb` | {'int': 4893} |
| `tmpfsOtherKb` | {'int': 4893} |
| `tmpfsRunKb` | {'int': 4893} |
| `tmpfsRunUserKb` | {'int': 4893} |
| `tmpfsTailnetKb` | {'int': 4893} |
| `tmpfsTotalUsedKb` | {'int': 4893} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4893} |
| `boundedLogPssKb` | {'int': 4893} |
| `boxNodeOtherPssKb` | {'int': 4893} |
| `boxSystemPssKb` | {'int': 4893} |
| `cookiePersistPssKb` | {'int': 4893} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4893} |
| `desktopOtherPssKb` | {'int': 4893} |
| `egressTunnelPssKb` | {'int': 4893} |
| `execDaemonPrimaryPssKb` | {'int': 4893} |
| `execDaemonWindowProcesses` | {'int': 4893} |
| `execDaemonWindowPssKb` | {'int': 4893} |
| `exitWatchPssKb` | {'int': 4893} |
| `kind` | {'str': 4893} |
| `memoryTuning` | {'bool': 4893} |
| `memoryWatchPssKb` | {'int': 4893} |
| `picomPssKb` | {'int': 4893} |
| `playwrightServerPssKb` | {'int': 4893} |
| `playwrightWorkerPssKb` | {'int': 4893} |
| `sandHostPssKb` | {'int': 4893} |
| `sessionSyncPssKb` | {'int': 4893} |
| `storeFusePssKb` | {'int': 4893} |
| `supervisorPssKb` | {'int': 4893} |
| `systemdJournaldPssKb` | {'int': 4893} |
| `systemdOtherPssKb` | {'int': 4893} |
| `trustAnchorsPssKb` | {'int': 4893} |
| `uaGovernorPssKb` | {'int': 4893} |
| `unrecognizedNodeProcesses` | {'int': 4893} |
| `unrecognizedNodePssKb` | {'int': 4893} |
| `unrecognizedOtherPssKb` | {'int': 4893} |
| `webBotAuthPssKb` | {'int': 4893} |
| `websockifyPssKb` | {'int': 4893} |
| `windowRouterPssKb` | {'int': 4893} |
| `x11vncPssKb` | {'int': 4893} |
| `xfcePanelPssKb` | {'int': 4893} |
| `xfwm4PssKb` | {'int': 4893} |
| `xvfbPssKb` | {'int': 4893} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1039} |
| `kind` | {'str': 1039} |
| `source` | {'str': 1039} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4893 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
