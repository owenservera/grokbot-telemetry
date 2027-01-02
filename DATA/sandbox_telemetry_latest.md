# sandbox_telemetry_parse — 2027-01-02 09:37:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7548301 lines=10783
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4869 |
| `process_role_sample` | 4869 |
| `store_fuse_start` | 1033 |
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
| `chromeBrowserPssKb` | {'int': 4869} |
| `chromeGpuPssKb` | {'int': 4869} |
| `chromeOtherPssKb` | {'int': 4869} |
| `chromeProcesses` | {'int': 4869} |
| `chromeProfiles` | {'int': 4869} |
| `chromeRendererMaxPssKb` | {'int': 4869} |
| `chromeRendererPssKb` | {'int': 4869} |
| `chromeRenderers` | {'int': 4869} |
| `chromeTabs` | {'int': 4869} |
| `chromeTabsProbedProfiles` | {'int': 4869} |
| `chromeUtilityPssKb` | {'int': 4869} |
| `desktopPssKb` | {'int': 4869} |
| `hostPssKb` | {'int': 4869} |
| `initMode` | {'str': 4869} |
| `kind` | {'str': 4869} |
| `memAvailableKb` | {'int': 4869} |
| `memTotalKb` | {'int': 4869} |
| `memoryTuning` | {'bool': 4869} |
| `otherPssKb` | {'int': 4869} |
| `processes` | {'int': 4869} |
| `pssFallbackProcesses` | {'int': 4869} |
| `pssShmemKb` | {'int': 4869} |
| `shmemKb` | {'int': 4869} |
| `systemdProcesses` | {'int': 4869} |
| `systemdPssKb` | {'int': 4869} |
| `tmpfsDevShmKb` | {'int': 4869} |
| `tmpfsOtherKb` | {'int': 4869} |
| `tmpfsRunKb` | {'int': 4869} |
| `tmpfsRunUserKb` | {'int': 4869} |
| `tmpfsTailnetKb` | {'int': 4869} |
| `tmpfsTotalUsedKb` | {'int': 4869} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4869} |
| `boundedLogPssKb` | {'int': 4869} |
| `boxNodeOtherPssKb` | {'int': 4869} |
| `boxSystemPssKb` | {'int': 4869} |
| `cookiePersistPssKb` | {'int': 4869} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4869} |
| `desktopOtherPssKb` | {'int': 4869} |
| `egressTunnelPssKb` | {'int': 4869} |
| `execDaemonPrimaryPssKb` | {'int': 4869} |
| `execDaemonWindowProcesses` | {'int': 4869} |
| `execDaemonWindowPssKb` | {'int': 4869} |
| `exitWatchPssKb` | {'int': 4869} |
| `kind` | {'str': 4869} |
| `memoryTuning` | {'bool': 4869} |
| `memoryWatchPssKb` | {'int': 4869} |
| `picomPssKb` | {'int': 4869} |
| `playwrightServerPssKb` | {'int': 4869} |
| `playwrightWorkerPssKb` | {'int': 4869} |
| `sandHostPssKb` | {'int': 4869} |
| `sessionSyncPssKb` | {'int': 4869} |
| `storeFusePssKb` | {'int': 4869} |
| `supervisorPssKb` | {'int': 4869} |
| `systemdJournaldPssKb` | {'int': 4869} |
| `systemdOtherPssKb` | {'int': 4869} |
| `trustAnchorsPssKb` | {'int': 4869} |
| `uaGovernorPssKb` | {'int': 4869} |
| `unrecognizedNodeProcesses` | {'int': 4869} |
| `unrecognizedNodePssKb` | {'int': 4869} |
| `unrecognizedOtherPssKb` | {'int': 4869} |
| `webBotAuthPssKb` | {'int': 4869} |
| `websockifyPssKb` | {'int': 4869} |
| `windowRouterPssKb` | {'int': 4869} |
| `x11vncPssKb` | {'int': 4869} |
| `xfcePanelPssKb` | {'int': 4869} |
| `xfwm4PssKb` | {'int': 4869} |
| `xvfbPssKb` | {'int': 4869} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1033} |
| `kind` | {'str': 1033} |
| `source` | {'str': 1033} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4869 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
