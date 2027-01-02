# sandbox_telemetry_parse — 2027-01-02 10:09:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7576371 lines=10825
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4887 |
| `process_role_sample` | 4887 |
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
| `chromeBrowserPssKb` | {'int': 4887} |
| `chromeGpuPssKb` | {'int': 4887} |
| `chromeOtherPssKb` | {'int': 4887} |
| `chromeProcesses` | {'int': 4887} |
| `chromeProfiles` | {'int': 4887} |
| `chromeRendererMaxPssKb` | {'int': 4887} |
| `chromeRendererPssKb` | {'int': 4887} |
| `chromeRenderers` | {'int': 4887} |
| `chromeTabs` | {'int': 4887} |
| `chromeTabsProbedProfiles` | {'int': 4887} |
| `chromeUtilityPssKb` | {'int': 4887} |
| `desktopPssKb` | {'int': 4887} |
| `hostPssKb` | {'int': 4887} |
| `initMode` | {'str': 4887} |
| `kind` | {'str': 4887} |
| `memAvailableKb` | {'int': 4887} |
| `memTotalKb` | {'int': 4887} |
| `memoryTuning` | {'bool': 4887} |
| `otherPssKb` | {'int': 4887} |
| `processes` | {'int': 4887} |
| `pssFallbackProcesses` | {'int': 4887} |
| `pssShmemKb` | {'int': 4887} |
| `shmemKb` | {'int': 4887} |
| `systemdProcesses` | {'int': 4887} |
| `systemdPssKb` | {'int': 4887} |
| `tmpfsDevShmKb` | {'int': 4887} |
| `tmpfsOtherKb` | {'int': 4887} |
| `tmpfsRunKb` | {'int': 4887} |
| `tmpfsRunUserKb` | {'int': 4887} |
| `tmpfsTailnetKb` | {'int': 4887} |
| `tmpfsTotalUsedKb` | {'int': 4887} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4887} |
| `boundedLogPssKb` | {'int': 4887} |
| `boxNodeOtherPssKb` | {'int': 4887} |
| `boxSystemPssKb` | {'int': 4887} |
| `cookiePersistPssKb` | {'int': 4887} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4887} |
| `desktopOtherPssKb` | {'int': 4887} |
| `egressTunnelPssKb` | {'int': 4887} |
| `execDaemonPrimaryPssKb` | {'int': 4887} |
| `execDaemonWindowProcesses` | {'int': 4887} |
| `execDaemonWindowPssKb` | {'int': 4887} |
| `exitWatchPssKb` | {'int': 4887} |
| `kind` | {'str': 4887} |
| `memoryTuning` | {'bool': 4887} |
| `memoryWatchPssKb` | {'int': 4887} |
| `picomPssKb` | {'int': 4887} |
| `playwrightServerPssKb` | {'int': 4887} |
| `playwrightWorkerPssKb` | {'int': 4887} |
| `sandHostPssKb` | {'int': 4887} |
| `sessionSyncPssKb` | {'int': 4887} |
| `storeFusePssKb` | {'int': 4887} |
| `supervisorPssKb` | {'int': 4887} |
| `systemdJournaldPssKb` | {'int': 4887} |
| `systemdOtherPssKb` | {'int': 4887} |
| `trustAnchorsPssKb` | {'int': 4887} |
| `uaGovernorPssKb` | {'int': 4887} |
| `unrecognizedNodeProcesses` | {'int': 4887} |
| `unrecognizedNodePssKb` | {'int': 4887} |
| `unrecognizedOtherPssKb` | {'int': 4887} |
| `webBotAuthPssKb` | {'int': 4887} |
| `websockifyPssKb` | {'int': 4887} |
| `windowRouterPssKb` | {'int': 4887} |
| `x11vncPssKb` | {'int': 4887} |
| `xfcePanelPssKb` | {'int': 4887} |
| `xfwm4PssKb` | {'int': 4887} |
| `xvfbPssKb` | {'int': 4887} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1039} |
| `kind` | {'str': 1039} |
| `source` | {'str': 1039} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4887 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
