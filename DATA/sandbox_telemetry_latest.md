# sandbox_telemetry_parse — 2027-01-02 01:58:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7049148 lines=10071
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4547 |
| `process_role_sample` | 4547 |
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
| `chromeBrowserPssKb` | {'int': 4547} |
| `chromeGpuPssKb` | {'int': 4547} |
| `chromeOtherPssKb` | {'int': 4547} |
| `chromeProcesses` | {'int': 4547} |
| `chromeProfiles` | {'int': 4547} |
| `chromeRendererMaxPssKb` | {'int': 4547} |
| `chromeRendererPssKb` | {'int': 4547} |
| `chromeRenderers` | {'int': 4547} |
| `chromeTabs` | {'int': 4547} |
| `chromeTabsProbedProfiles` | {'int': 4547} |
| `chromeUtilityPssKb` | {'int': 4547} |
| `desktopPssKb` | {'int': 4547} |
| `hostPssKb` | {'int': 4547} |
| `initMode` | {'str': 4547} |
| `kind` | {'str': 4547} |
| `memAvailableKb` | {'int': 4547} |
| `memTotalKb` | {'int': 4547} |
| `memoryTuning` | {'bool': 4547} |
| `otherPssKb` | {'int': 4547} |
| `processes` | {'int': 4547} |
| `pssFallbackProcesses` | {'int': 4547} |
| `pssShmemKb` | {'int': 4547} |
| `shmemKb` | {'int': 4547} |
| `systemdProcesses` | {'int': 4547} |
| `systemdPssKb` | {'int': 4547} |
| `tmpfsDevShmKb` | {'int': 4547} |
| `tmpfsOtherKb` | {'int': 4547} |
| `tmpfsRunKb` | {'int': 4547} |
| `tmpfsRunUserKb` | {'int': 4547} |
| `tmpfsTailnetKb` | {'int': 4547} |
| `tmpfsTotalUsedKb` | {'int': 4547} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4547} |
| `boundedLogPssKb` | {'int': 4547} |
| `boxNodeOtherPssKb` | {'int': 4547} |
| `boxSystemPssKb` | {'int': 4547} |
| `cookiePersistPssKb` | {'int': 4547} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4547} |
| `desktopOtherPssKb` | {'int': 4547} |
| `egressTunnelPssKb` | {'int': 4547} |
| `execDaemonPrimaryPssKb` | {'int': 4547} |
| `execDaemonWindowProcesses` | {'int': 4547} |
| `execDaemonWindowPssKb` | {'int': 4547} |
| `exitWatchPssKb` | {'int': 4547} |
| `kind` | {'str': 4547} |
| `memoryTuning` | {'bool': 4547} |
| `memoryWatchPssKb` | {'int': 4547} |
| `picomPssKb` | {'int': 4547} |
| `playwrightServerPssKb` | {'int': 4547} |
| `playwrightWorkerPssKb` | {'int': 4547} |
| `sandHostPssKb` | {'int': 4547} |
| `sessionSyncPssKb` | {'int': 4547} |
| `storeFusePssKb` | {'int': 4547} |
| `supervisorPssKb` | {'int': 4547} |
| `systemdJournaldPssKb` | {'int': 4547} |
| `systemdOtherPssKb` | {'int': 4547} |
| `trustAnchorsPssKb` | {'int': 4547} |
| `uaGovernorPssKb` | {'int': 4547} |
| `unrecognizedNodeProcesses` | {'int': 4547} |
| `unrecognizedNodePssKb` | {'int': 4547} |
| `unrecognizedOtherPssKb` | {'int': 4547} |
| `webBotAuthPssKb` | {'int': 4547} |
| `websockifyPssKb` | {'int': 4547} |
| `windowRouterPssKb` | {'int': 4547} |
| `x11vncPssKb` | {'int': 4547} |
| `xfcePanelPssKb` | {'int': 4547} |
| `xfwm4PssKb` | {'int': 4547} |
| `xvfbPssKb` | {'int': 4547} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4547 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
