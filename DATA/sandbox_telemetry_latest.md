# sandbox_telemetry_parse — 2027-01-01 21:19:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6751643 lines=9648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4355 |
| `process_role_sample` | 4355 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4355} |
| `chromeGpuPssKb` | {'int': 4355} |
| `chromeOtherPssKb` | {'int': 4355} |
| `chromeProcesses` | {'int': 4355} |
| `chromeProfiles` | {'int': 4355} |
| `chromeRendererMaxPssKb` | {'int': 4355} |
| `chromeRendererPssKb` | {'int': 4355} |
| `chromeRenderers` | {'int': 4355} |
| `chromeTabs` | {'int': 4355} |
| `chromeTabsProbedProfiles` | {'int': 4355} |
| `chromeUtilityPssKb` | {'int': 4355} |
| `desktopPssKb` | {'int': 4355} |
| `hostPssKb` | {'int': 4355} |
| `initMode` | {'str': 4355} |
| `kind` | {'str': 4355} |
| `memAvailableKb` | {'int': 4355} |
| `memTotalKb` | {'int': 4355} |
| `memoryTuning` | {'bool': 4355} |
| `otherPssKb` | {'int': 4355} |
| `processes` | {'int': 4355} |
| `pssFallbackProcesses` | {'int': 4355} |
| `pssShmemKb` | {'int': 4355} |
| `shmemKb` | {'int': 4355} |
| `systemdProcesses` | {'int': 4355} |
| `systemdPssKb` | {'int': 4355} |
| `tmpfsDevShmKb` | {'int': 4355} |
| `tmpfsOtherKb` | {'int': 4355} |
| `tmpfsRunKb` | {'int': 4355} |
| `tmpfsRunUserKb` | {'int': 4355} |
| `tmpfsTailnetKb` | {'int': 4355} |
| `tmpfsTotalUsedKb` | {'int': 4355} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4355} |
| `boundedLogPssKb` | {'int': 4355} |
| `boxNodeOtherPssKb` | {'int': 4355} |
| `boxSystemPssKb` | {'int': 4355} |
| `cookiePersistPssKb` | {'int': 4355} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4355} |
| `desktopOtherPssKb` | {'int': 4355} |
| `egressTunnelPssKb` | {'int': 4355} |
| `execDaemonPrimaryPssKb` | {'int': 4355} |
| `execDaemonWindowProcesses` | {'int': 4355} |
| `execDaemonWindowPssKb` | {'int': 4355} |
| `exitWatchPssKb` | {'int': 4355} |
| `kind` | {'str': 4355} |
| `memoryTuning` | {'bool': 4355} |
| `memoryWatchPssKb` | {'int': 4355} |
| `picomPssKb` | {'int': 4355} |
| `playwrightServerPssKb` | {'int': 4355} |
| `playwrightWorkerPssKb` | {'int': 4355} |
| `sandHostPssKb` | {'int': 4355} |
| `sessionSyncPssKb` | {'int': 4355} |
| `storeFusePssKb` | {'int': 4355} |
| `supervisorPssKb` | {'int': 4355} |
| `systemdJournaldPssKb` | {'int': 4355} |
| `systemdOtherPssKb` | {'int': 4355} |
| `trustAnchorsPssKb` | {'int': 4355} |
| `uaGovernorPssKb` | {'int': 4355} |
| `unrecognizedNodeProcesses` | {'int': 4355} |
| `unrecognizedNodePssKb` | {'int': 4355} |
| `unrecognizedOtherPssKb` | {'int': 4355} |
| `webBotAuthPssKb` | {'int': 4355} |
| `websockifyPssKb` | {'int': 4355} |
| `windowRouterPssKb` | {'int': 4355} |
| `x11vncPssKb` | {'int': 4355} |
| `xfcePanelPssKb` | {'int': 4355} |
| `xfwm4PssKb` | {'int': 4355} |
| `xvfbPssKb` | {'int': 4355} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4355 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
