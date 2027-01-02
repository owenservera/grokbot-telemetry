# sandbox_telemetry_parse — 2027-01-02 10:09:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7577904 lines=10827
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4888 |
| `process_role_sample` | 4888 |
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
| `chromeBrowserPssKb` | {'int': 4888} |
| `chromeGpuPssKb` | {'int': 4888} |
| `chromeOtherPssKb` | {'int': 4888} |
| `chromeProcesses` | {'int': 4888} |
| `chromeProfiles` | {'int': 4888} |
| `chromeRendererMaxPssKb` | {'int': 4888} |
| `chromeRendererPssKb` | {'int': 4888} |
| `chromeRenderers` | {'int': 4888} |
| `chromeTabs` | {'int': 4888} |
| `chromeTabsProbedProfiles` | {'int': 4888} |
| `chromeUtilityPssKb` | {'int': 4888} |
| `desktopPssKb` | {'int': 4888} |
| `hostPssKb` | {'int': 4888} |
| `initMode` | {'str': 4888} |
| `kind` | {'str': 4888} |
| `memAvailableKb` | {'int': 4888} |
| `memTotalKb` | {'int': 4888} |
| `memoryTuning` | {'bool': 4888} |
| `otherPssKb` | {'int': 4888} |
| `processes` | {'int': 4888} |
| `pssFallbackProcesses` | {'int': 4888} |
| `pssShmemKb` | {'int': 4888} |
| `shmemKb` | {'int': 4888} |
| `systemdProcesses` | {'int': 4888} |
| `systemdPssKb` | {'int': 4888} |
| `tmpfsDevShmKb` | {'int': 4888} |
| `tmpfsOtherKb` | {'int': 4888} |
| `tmpfsRunKb` | {'int': 4888} |
| `tmpfsRunUserKb` | {'int': 4888} |
| `tmpfsTailnetKb` | {'int': 4888} |
| `tmpfsTotalUsedKb` | {'int': 4888} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4888} |
| `boundedLogPssKb` | {'int': 4888} |
| `boxNodeOtherPssKb` | {'int': 4888} |
| `boxSystemPssKb` | {'int': 4888} |
| `cookiePersistPssKb` | {'int': 4888} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4888} |
| `desktopOtherPssKb` | {'int': 4888} |
| `egressTunnelPssKb` | {'int': 4888} |
| `execDaemonPrimaryPssKb` | {'int': 4888} |
| `execDaemonWindowProcesses` | {'int': 4888} |
| `execDaemonWindowPssKb` | {'int': 4888} |
| `exitWatchPssKb` | {'int': 4888} |
| `kind` | {'str': 4888} |
| `memoryTuning` | {'bool': 4888} |
| `memoryWatchPssKb` | {'int': 4888} |
| `picomPssKb` | {'int': 4888} |
| `playwrightServerPssKb` | {'int': 4888} |
| `playwrightWorkerPssKb` | {'int': 4888} |
| `sandHostPssKb` | {'int': 4888} |
| `sessionSyncPssKb` | {'int': 4888} |
| `storeFusePssKb` | {'int': 4888} |
| `supervisorPssKb` | {'int': 4888} |
| `systemdJournaldPssKb` | {'int': 4888} |
| `systemdOtherPssKb` | {'int': 4888} |
| `trustAnchorsPssKb` | {'int': 4888} |
| `uaGovernorPssKb` | {'int': 4888} |
| `unrecognizedNodeProcesses` | {'int': 4888} |
| `unrecognizedNodePssKb` | {'int': 4888} |
| `unrecognizedOtherPssKb` | {'int': 4888} |
| `webBotAuthPssKb` | {'int': 4888} |
| `websockifyPssKb` | {'int': 4888} |
| `windowRouterPssKb` | {'int': 4888} |
| `x11vncPssKb` | {'int': 4888} |
| `xfcePanelPssKb` | {'int': 4888} |
| `xfwm4PssKb` | {'int': 4888} |
| `xvfbPssKb` | {'int': 4888} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1039} |
| `kind` | {'str': 1039} |
| `source` | {'str': 1039} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4888 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
