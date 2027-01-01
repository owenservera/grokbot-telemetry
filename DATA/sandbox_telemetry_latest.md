# sandbox_telemetry_parse — 2027-01-01 17:58:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6534575 lines=9337
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4215 |
| `process_role_sample` | 4215 |
| `store_fuse_start` | 895 |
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
| `chromeBrowserPssKb` | {'int': 4215} |
| `chromeGpuPssKb` | {'int': 4215} |
| `chromeOtherPssKb` | {'int': 4215} |
| `chromeProcesses` | {'int': 4215} |
| `chromeProfiles` | {'int': 4215} |
| `chromeRendererMaxPssKb` | {'int': 4215} |
| `chromeRendererPssKb` | {'int': 4215} |
| `chromeRenderers` | {'int': 4215} |
| `chromeTabs` | {'int': 4215} |
| `chromeTabsProbedProfiles` | {'int': 4215} |
| `chromeUtilityPssKb` | {'int': 4215} |
| `desktopPssKb` | {'int': 4215} |
| `hostPssKb` | {'int': 4215} |
| `initMode` | {'str': 4215} |
| `kind` | {'str': 4215} |
| `memAvailableKb` | {'int': 4215} |
| `memTotalKb` | {'int': 4215} |
| `memoryTuning` | {'bool': 4215} |
| `otherPssKb` | {'int': 4215} |
| `processes` | {'int': 4215} |
| `pssFallbackProcesses` | {'int': 4215} |
| `pssShmemKb` | {'int': 4215} |
| `shmemKb` | {'int': 4215} |
| `systemdProcesses` | {'int': 4215} |
| `systemdPssKb` | {'int': 4215} |
| `tmpfsDevShmKb` | {'int': 4215} |
| `tmpfsOtherKb` | {'int': 4215} |
| `tmpfsRunKb` | {'int': 4215} |
| `tmpfsRunUserKb` | {'int': 4215} |
| `tmpfsTailnetKb` | {'int': 4215} |
| `tmpfsTotalUsedKb` | {'int': 4215} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4215} |
| `boundedLogPssKb` | {'int': 4215} |
| `boxNodeOtherPssKb` | {'int': 4215} |
| `boxSystemPssKb` | {'int': 4215} |
| `cookiePersistPssKb` | {'int': 4215} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4215} |
| `desktopOtherPssKb` | {'int': 4215} |
| `egressTunnelPssKb` | {'int': 4215} |
| `execDaemonPrimaryPssKb` | {'int': 4215} |
| `execDaemonWindowProcesses` | {'int': 4215} |
| `execDaemonWindowPssKb` | {'int': 4215} |
| `exitWatchPssKb` | {'int': 4215} |
| `kind` | {'str': 4215} |
| `memoryTuning` | {'bool': 4215} |
| `memoryWatchPssKb` | {'int': 4215} |
| `picomPssKb` | {'int': 4215} |
| `playwrightServerPssKb` | {'int': 4215} |
| `playwrightWorkerPssKb` | {'int': 4215} |
| `sandHostPssKb` | {'int': 4215} |
| `sessionSyncPssKb` | {'int': 4215} |
| `storeFusePssKb` | {'int': 4215} |
| `supervisorPssKb` | {'int': 4215} |
| `systemdJournaldPssKb` | {'int': 4215} |
| `systemdOtherPssKb` | {'int': 4215} |
| `trustAnchorsPssKb` | {'int': 4215} |
| `uaGovernorPssKb` | {'int': 4215} |
| `unrecognizedNodeProcesses` | {'int': 4215} |
| `unrecognizedNodePssKb` | {'int': 4215} |
| `unrecognizedOtherPssKb` | {'int': 4215} |
| `webBotAuthPssKb` | {'int': 4215} |
| `websockifyPssKb` | {'int': 4215} |
| `windowRouterPssKb` | {'int': 4215} |
| `x11vncPssKb` | {'int': 4215} |
| `xfcePanelPssKb` | {'int': 4215} |
| `xfwm4PssKb` | {'int': 4215} |
| `xvfbPssKb` | {'int': 4215} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 895} |
| `kind` | {'str': 895} |
| `source` | {'str': 895} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4215 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
