# sandbox_telemetry_parse — 2027-01-02 16:48:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8028654 lines=11464
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5179 |
| `process_role_sample` | 5179 |
| `store_fuse_start` | 1094 |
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
| `chromeBrowserPssKb` | {'int': 5179} |
| `chromeGpuPssKb` | {'int': 5179} |
| `chromeOtherPssKb` | {'int': 5179} |
| `chromeProcesses` | {'int': 5179} |
| `chromeProfiles` | {'int': 5179} |
| `chromeRendererMaxPssKb` | {'int': 5179} |
| `chromeRendererPssKb` | {'int': 5179} |
| `chromeRenderers` | {'int': 5179} |
| `chromeTabs` | {'int': 5179} |
| `chromeTabsProbedProfiles` | {'int': 5179} |
| `chromeUtilityPssKb` | {'int': 5179} |
| `desktopPssKb` | {'int': 5179} |
| `hostPssKb` | {'int': 5179} |
| `initMode` | {'str': 5179} |
| `kind` | {'str': 5179} |
| `memAvailableKb` | {'int': 5179} |
| `memTotalKb` | {'int': 5179} |
| `memoryTuning` | {'bool': 5179} |
| `otherPssKb` | {'int': 5179} |
| `processes` | {'int': 5179} |
| `pssFallbackProcesses` | {'int': 5179} |
| `pssShmemKb` | {'int': 5179} |
| `shmemKb` | {'int': 5179} |
| `systemdProcesses` | {'int': 5179} |
| `systemdPssKb` | {'int': 5179} |
| `tmpfsDevShmKb` | {'int': 5179} |
| `tmpfsOtherKb` | {'int': 5179} |
| `tmpfsRunKb` | {'int': 5179} |
| `tmpfsRunUserKb` | {'int': 5179} |
| `tmpfsTailnetKb` | {'int': 5179} |
| `tmpfsTotalUsedKb` | {'int': 5179} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5179} |
| `boundedLogPssKb` | {'int': 5179} |
| `boxNodeOtherPssKb` | {'int': 5179} |
| `boxSystemPssKb` | {'int': 5179} |
| `cookiePersistPssKb` | {'int': 5179} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5179} |
| `desktopOtherPssKb` | {'int': 5179} |
| `egressTunnelPssKb` | {'int': 5179} |
| `execDaemonPrimaryPssKb` | {'int': 5179} |
| `execDaemonWindowProcesses` | {'int': 5179} |
| `execDaemonWindowPssKb` | {'int': 5179} |
| `exitWatchPssKb` | {'int': 5179} |
| `kind` | {'str': 5179} |
| `memoryTuning` | {'bool': 5179} |
| `memoryWatchPssKb` | {'int': 5179} |
| `picomPssKb` | {'int': 5179} |
| `playwrightServerPssKb` | {'int': 5179} |
| `playwrightWorkerPssKb` | {'int': 5179} |
| `sandHostPssKb` | {'int': 5179} |
| `sessionSyncPssKb` | {'int': 5179} |
| `storeFusePssKb` | {'int': 5179} |
| `supervisorPssKb` | {'int': 5179} |
| `systemdJournaldPssKb` | {'int': 5179} |
| `systemdOtherPssKb` | {'int': 5179} |
| `trustAnchorsPssKb` | {'int': 5179} |
| `uaGovernorPssKb` | {'int': 5179} |
| `unrecognizedNodeProcesses` | {'int': 5179} |
| `unrecognizedNodePssKb` | {'int': 5179} |
| `unrecognizedOtherPssKb` | {'int': 5179} |
| `webBotAuthPssKb` | {'int': 5179} |
| `websockifyPssKb` | {'int': 5179} |
| `windowRouterPssKb` | {'int': 5179} |
| `x11vncPssKb` | {'int': 5179} |
| `xfcePanelPssKb` | {'int': 5179} |
| `xfwm4PssKb` | {'int': 5179} |
| `xvfbPssKb` | {'int': 5179} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1094} |
| `kind` | {'str': 1094} |
| `source` | {'str': 1094} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5179 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
