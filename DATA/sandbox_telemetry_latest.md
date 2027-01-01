# sandbox_telemetry_parse — 2027-01-01 08:56:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5960584 lines=8512
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3845 |
| `process_role_sample` | 3845 |
| `store_fuse_start` | 810 |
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
| `chromeBrowserPssKb` | {'int': 3845} |
| `chromeGpuPssKb` | {'int': 3845} |
| `chromeOtherPssKb` | {'int': 3845} |
| `chromeProcesses` | {'int': 3845} |
| `chromeProfiles` | {'int': 3845} |
| `chromeRendererMaxPssKb` | {'int': 3845} |
| `chromeRendererPssKb` | {'int': 3845} |
| `chromeRenderers` | {'int': 3845} |
| `chromeTabs` | {'int': 3845} |
| `chromeTabsProbedProfiles` | {'int': 3845} |
| `chromeUtilityPssKb` | {'int': 3845} |
| `desktopPssKb` | {'int': 3845} |
| `hostPssKb` | {'int': 3845} |
| `initMode` | {'str': 3845} |
| `kind` | {'str': 3845} |
| `memAvailableKb` | {'int': 3845} |
| `memTotalKb` | {'int': 3845} |
| `memoryTuning` | {'bool': 3845} |
| `otherPssKb` | {'int': 3845} |
| `processes` | {'int': 3845} |
| `pssFallbackProcesses` | {'int': 3845} |
| `pssShmemKb` | {'int': 3845} |
| `shmemKb` | {'int': 3845} |
| `systemdProcesses` | {'int': 3845} |
| `systemdPssKb` | {'int': 3845} |
| `tmpfsDevShmKb` | {'int': 3845} |
| `tmpfsOtherKb` | {'int': 3845} |
| `tmpfsRunKb` | {'int': 3845} |
| `tmpfsRunUserKb` | {'int': 3845} |
| `tmpfsTailnetKb` | {'int': 3845} |
| `tmpfsTotalUsedKb` | {'int': 3845} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3845} |
| `boundedLogPssKb` | {'int': 3845} |
| `boxNodeOtherPssKb` | {'int': 3845} |
| `boxSystemPssKb` | {'int': 3845} |
| `cookiePersistPssKb` | {'int': 3845} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3845} |
| `desktopOtherPssKb` | {'int': 3845} |
| `egressTunnelPssKb` | {'int': 3845} |
| `execDaemonPrimaryPssKb` | {'int': 3845} |
| `execDaemonWindowProcesses` | {'int': 3845} |
| `execDaemonWindowPssKb` | {'int': 3845} |
| `exitWatchPssKb` | {'int': 3845} |
| `kind` | {'str': 3845} |
| `memoryTuning` | {'bool': 3845} |
| `memoryWatchPssKb` | {'int': 3845} |
| `picomPssKb` | {'int': 3845} |
| `playwrightServerPssKb` | {'int': 3845} |
| `playwrightWorkerPssKb` | {'int': 3845} |
| `sandHostPssKb` | {'int': 3845} |
| `sessionSyncPssKb` | {'int': 3845} |
| `storeFusePssKb` | {'int': 3845} |
| `supervisorPssKb` | {'int': 3845} |
| `systemdJournaldPssKb` | {'int': 3845} |
| `systemdOtherPssKb` | {'int': 3845} |
| `trustAnchorsPssKb` | {'int': 3845} |
| `uaGovernorPssKb` | {'int': 3845} |
| `unrecognizedNodeProcesses` | {'int': 3845} |
| `unrecognizedNodePssKb` | {'int': 3845} |
| `unrecognizedOtherPssKb` | {'int': 3845} |
| `webBotAuthPssKb` | {'int': 3845} |
| `websockifyPssKb` | {'int': 3845} |
| `windowRouterPssKb` | {'int': 3845} |
| `x11vncPssKb` | {'int': 3845} |
| `xfcePanelPssKb` | {'int': 3845} |
| `xfwm4PssKb` | {'int': 3845} |
| `xvfbPssKb` | {'int': 3845} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 810} |
| `kind` | {'str': 810} |
| `source` | {'str': 810} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3845 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
