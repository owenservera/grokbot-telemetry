# sandbox_telemetry_parse — 2027-01-02 01:07:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6988796 lines=9986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4508 |
| `process_role_sample` | 4508 |
| `store_fuse_start` | 958 |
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
| `chromeBrowserPssKb` | {'int': 4508} |
| `chromeGpuPssKb` | {'int': 4508} |
| `chromeOtherPssKb` | {'int': 4508} |
| `chromeProcesses` | {'int': 4508} |
| `chromeProfiles` | {'int': 4508} |
| `chromeRendererMaxPssKb` | {'int': 4508} |
| `chromeRendererPssKb` | {'int': 4508} |
| `chromeRenderers` | {'int': 4508} |
| `chromeTabs` | {'int': 4508} |
| `chromeTabsProbedProfiles` | {'int': 4508} |
| `chromeUtilityPssKb` | {'int': 4508} |
| `desktopPssKb` | {'int': 4508} |
| `hostPssKb` | {'int': 4508} |
| `initMode` | {'str': 4508} |
| `kind` | {'str': 4508} |
| `memAvailableKb` | {'int': 4508} |
| `memTotalKb` | {'int': 4508} |
| `memoryTuning` | {'bool': 4508} |
| `otherPssKb` | {'int': 4508} |
| `processes` | {'int': 4508} |
| `pssFallbackProcesses` | {'int': 4508} |
| `pssShmemKb` | {'int': 4508} |
| `shmemKb` | {'int': 4508} |
| `systemdProcesses` | {'int': 4508} |
| `systemdPssKb` | {'int': 4508} |
| `tmpfsDevShmKb` | {'int': 4508} |
| `tmpfsOtherKb` | {'int': 4508} |
| `tmpfsRunKb` | {'int': 4508} |
| `tmpfsRunUserKb` | {'int': 4508} |
| `tmpfsTailnetKb` | {'int': 4508} |
| `tmpfsTotalUsedKb` | {'int': 4508} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4508} |
| `boundedLogPssKb` | {'int': 4508} |
| `boxNodeOtherPssKb` | {'int': 4508} |
| `boxSystemPssKb` | {'int': 4508} |
| `cookiePersistPssKb` | {'int': 4508} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4508} |
| `desktopOtherPssKb` | {'int': 4508} |
| `egressTunnelPssKb` | {'int': 4508} |
| `execDaemonPrimaryPssKb` | {'int': 4508} |
| `execDaemonWindowProcesses` | {'int': 4508} |
| `execDaemonWindowPssKb` | {'int': 4508} |
| `exitWatchPssKb` | {'int': 4508} |
| `kind` | {'str': 4508} |
| `memoryTuning` | {'bool': 4508} |
| `memoryWatchPssKb` | {'int': 4508} |
| `picomPssKb` | {'int': 4508} |
| `playwrightServerPssKb` | {'int': 4508} |
| `playwrightWorkerPssKb` | {'int': 4508} |
| `sandHostPssKb` | {'int': 4508} |
| `sessionSyncPssKb` | {'int': 4508} |
| `storeFusePssKb` | {'int': 4508} |
| `supervisorPssKb` | {'int': 4508} |
| `systemdJournaldPssKb` | {'int': 4508} |
| `systemdOtherPssKb` | {'int': 4508} |
| `trustAnchorsPssKb` | {'int': 4508} |
| `uaGovernorPssKb` | {'int': 4508} |
| `unrecognizedNodeProcesses` | {'int': 4508} |
| `unrecognizedNodePssKb` | {'int': 4508} |
| `unrecognizedOtherPssKb` | {'int': 4508} |
| `webBotAuthPssKb` | {'int': 4508} |
| `websockifyPssKb` | {'int': 4508} |
| `windowRouterPssKb` | {'int': 4508} |
| `x11vncPssKb` | {'int': 4508} |
| `xfcePanelPssKb` | {'int': 4508} |
| `xfwm4PssKb` | {'int': 4508} |
| `xvfbPssKb` | {'int': 4508} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 958} |
| `kind` | {'str': 958} |
| `source` | {'str': 958} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4508 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
