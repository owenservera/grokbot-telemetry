# sandbox_telemetry_parse — 2027-01-02 09:24:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7534260 lines=10762
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4860 |
| `process_role_sample` | 4860 |
| `store_fuse_start` | 1030 |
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
| `chromeBrowserPssKb` | {'int': 4860} |
| `chromeGpuPssKb` | {'int': 4860} |
| `chromeOtherPssKb` | {'int': 4860} |
| `chromeProcesses` | {'int': 4860} |
| `chromeProfiles` | {'int': 4860} |
| `chromeRendererMaxPssKb` | {'int': 4860} |
| `chromeRendererPssKb` | {'int': 4860} |
| `chromeRenderers` | {'int': 4860} |
| `chromeTabs` | {'int': 4860} |
| `chromeTabsProbedProfiles` | {'int': 4860} |
| `chromeUtilityPssKb` | {'int': 4860} |
| `desktopPssKb` | {'int': 4860} |
| `hostPssKb` | {'int': 4860} |
| `initMode` | {'str': 4860} |
| `kind` | {'str': 4860} |
| `memAvailableKb` | {'int': 4860} |
| `memTotalKb` | {'int': 4860} |
| `memoryTuning` | {'bool': 4860} |
| `otherPssKb` | {'int': 4860} |
| `processes` | {'int': 4860} |
| `pssFallbackProcesses` | {'int': 4860} |
| `pssShmemKb` | {'int': 4860} |
| `shmemKb` | {'int': 4860} |
| `systemdProcesses` | {'int': 4860} |
| `systemdPssKb` | {'int': 4860} |
| `tmpfsDevShmKb` | {'int': 4860} |
| `tmpfsOtherKb` | {'int': 4860} |
| `tmpfsRunKb` | {'int': 4860} |
| `tmpfsRunUserKb` | {'int': 4860} |
| `tmpfsTailnetKb` | {'int': 4860} |
| `tmpfsTotalUsedKb` | {'int': 4860} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4860} |
| `boundedLogPssKb` | {'int': 4860} |
| `boxNodeOtherPssKb` | {'int': 4860} |
| `boxSystemPssKb` | {'int': 4860} |
| `cookiePersistPssKb` | {'int': 4860} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4860} |
| `desktopOtherPssKb` | {'int': 4860} |
| `egressTunnelPssKb` | {'int': 4860} |
| `execDaemonPrimaryPssKb` | {'int': 4860} |
| `execDaemonWindowProcesses` | {'int': 4860} |
| `execDaemonWindowPssKb` | {'int': 4860} |
| `exitWatchPssKb` | {'int': 4860} |
| `kind` | {'str': 4860} |
| `memoryTuning` | {'bool': 4860} |
| `memoryWatchPssKb` | {'int': 4860} |
| `picomPssKb` | {'int': 4860} |
| `playwrightServerPssKb` | {'int': 4860} |
| `playwrightWorkerPssKb` | {'int': 4860} |
| `sandHostPssKb` | {'int': 4860} |
| `sessionSyncPssKb` | {'int': 4860} |
| `storeFusePssKb` | {'int': 4860} |
| `supervisorPssKb` | {'int': 4860} |
| `systemdJournaldPssKb` | {'int': 4860} |
| `systemdOtherPssKb` | {'int': 4860} |
| `trustAnchorsPssKb` | {'int': 4860} |
| `uaGovernorPssKb` | {'int': 4860} |
| `unrecognizedNodeProcesses` | {'int': 4860} |
| `unrecognizedNodePssKb` | {'int': 4860} |
| `unrecognizedOtherPssKb` | {'int': 4860} |
| `webBotAuthPssKb` | {'int': 4860} |
| `websockifyPssKb` | {'int': 4860} |
| `windowRouterPssKb` | {'int': 4860} |
| `x11vncPssKb` | {'int': 4860} |
| `xfcePanelPssKb` | {'int': 4860} |
| `xfwm4PssKb` | {'int': 4860} |
| `xvfbPssKb` | {'int': 4860} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1030} |
| `kind` | {'str': 1030} |
| `source` | {'str': 1030} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4860 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
