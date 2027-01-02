# sandbox_telemetry_parse — 2027-01-02 16:22:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7993190 lines=11416
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5156 |
| `process_role_sample` | 5156 |
| `store_fuse_start` | 1092 |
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
| `chromeBrowserPssKb` | {'int': 5156} |
| `chromeGpuPssKb` | {'int': 5156} |
| `chromeOtherPssKb` | {'int': 5156} |
| `chromeProcesses` | {'int': 5156} |
| `chromeProfiles` | {'int': 5156} |
| `chromeRendererMaxPssKb` | {'int': 5156} |
| `chromeRendererPssKb` | {'int': 5156} |
| `chromeRenderers` | {'int': 5156} |
| `chromeTabs` | {'int': 5156} |
| `chromeTabsProbedProfiles` | {'int': 5156} |
| `chromeUtilityPssKb` | {'int': 5156} |
| `desktopPssKb` | {'int': 5156} |
| `hostPssKb` | {'int': 5156} |
| `initMode` | {'str': 5156} |
| `kind` | {'str': 5156} |
| `memAvailableKb` | {'int': 5156} |
| `memTotalKb` | {'int': 5156} |
| `memoryTuning` | {'bool': 5156} |
| `otherPssKb` | {'int': 5156} |
| `processes` | {'int': 5156} |
| `pssFallbackProcesses` | {'int': 5156} |
| `pssShmemKb` | {'int': 5156} |
| `shmemKb` | {'int': 5156} |
| `systemdProcesses` | {'int': 5156} |
| `systemdPssKb` | {'int': 5156} |
| `tmpfsDevShmKb` | {'int': 5156} |
| `tmpfsOtherKb` | {'int': 5156} |
| `tmpfsRunKb` | {'int': 5156} |
| `tmpfsRunUserKb` | {'int': 5156} |
| `tmpfsTailnetKb` | {'int': 5156} |
| `tmpfsTotalUsedKb` | {'int': 5156} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5156} |
| `boundedLogPssKb` | {'int': 5156} |
| `boxNodeOtherPssKb` | {'int': 5156} |
| `boxSystemPssKb` | {'int': 5156} |
| `cookiePersistPssKb` | {'int': 5156} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5156} |
| `desktopOtherPssKb` | {'int': 5156} |
| `egressTunnelPssKb` | {'int': 5156} |
| `execDaemonPrimaryPssKb` | {'int': 5156} |
| `execDaemonWindowProcesses` | {'int': 5156} |
| `execDaemonWindowPssKb` | {'int': 5156} |
| `exitWatchPssKb` | {'int': 5156} |
| `kind` | {'str': 5156} |
| `memoryTuning` | {'bool': 5156} |
| `memoryWatchPssKb` | {'int': 5156} |
| `picomPssKb` | {'int': 5156} |
| `playwrightServerPssKb` | {'int': 5156} |
| `playwrightWorkerPssKb` | {'int': 5156} |
| `sandHostPssKb` | {'int': 5156} |
| `sessionSyncPssKb` | {'int': 5156} |
| `storeFusePssKb` | {'int': 5156} |
| `supervisorPssKb` | {'int': 5156} |
| `systemdJournaldPssKb` | {'int': 5156} |
| `systemdOtherPssKb` | {'int': 5156} |
| `trustAnchorsPssKb` | {'int': 5156} |
| `uaGovernorPssKb` | {'int': 5156} |
| `unrecognizedNodeProcesses` | {'int': 5156} |
| `unrecognizedNodePssKb` | {'int': 5156} |
| `unrecognizedOtherPssKb` | {'int': 5156} |
| `webBotAuthPssKb` | {'int': 5156} |
| `websockifyPssKb` | {'int': 5156} |
| `windowRouterPssKb` | {'int': 5156} |
| `x11vncPssKb` | {'int': 5156} |
| `xfcePanelPssKb` | {'int': 5156} |
| `xfwm4PssKb` | {'int': 5156} |
| `xvfbPssKb` | {'int': 5156} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1092} |
| `kind` | {'str': 1092} |
| `source` | {'str': 1092} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5156 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
