# sandbox_telemetry_parse — 2027-01-01 22:45:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6837095 lines=9772
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4410 |
| `process_role_sample` | 4410 |
| `store_fuse_start` | 940 |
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
| `chromeBrowserPssKb` | {'int': 4410} |
| `chromeGpuPssKb` | {'int': 4410} |
| `chromeOtherPssKb` | {'int': 4410} |
| `chromeProcesses` | {'int': 4410} |
| `chromeProfiles` | {'int': 4410} |
| `chromeRendererMaxPssKb` | {'int': 4410} |
| `chromeRendererPssKb` | {'int': 4410} |
| `chromeRenderers` | {'int': 4410} |
| `chromeTabs` | {'int': 4410} |
| `chromeTabsProbedProfiles` | {'int': 4410} |
| `chromeUtilityPssKb` | {'int': 4410} |
| `desktopPssKb` | {'int': 4410} |
| `hostPssKb` | {'int': 4410} |
| `initMode` | {'str': 4410} |
| `kind` | {'str': 4410} |
| `memAvailableKb` | {'int': 4410} |
| `memTotalKb` | {'int': 4410} |
| `memoryTuning` | {'bool': 4410} |
| `otherPssKb` | {'int': 4410} |
| `processes` | {'int': 4410} |
| `pssFallbackProcesses` | {'int': 4410} |
| `pssShmemKb` | {'int': 4410} |
| `shmemKb` | {'int': 4410} |
| `systemdProcesses` | {'int': 4410} |
| `systemdPssKb` | {'int': 4410} |
| `tmpfsDevShmKb` | {'int': 4410} |
| `tmpfsOtherKb` | {'int': 4410} |
| `tmpfsRunKb` | {'int': 4410} |
| `tmpfsRunUserKb` | {'int': 4410} |
| `tmpfsTailnetKb` | {'int': 4410} |
| `tmpfsTotalUsedKb` | {'int': 4410} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4410} |
| `boundedLogPssKb` | {'int': 4410} |
| `boxNodeOtherPssKb` | {'int': 4410} |
| `boxSystemPssKb` | {'int': 4410} |
| `cookiePersistPssKb` | {'int': 4410} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4410} |
| `desktopOtherPssKb` | {'int': 4410} |
| `egressTunnelPssKb` | {'int': 4410} |
| `execDaemonPrimaryPssKb` | {'int': 4410} |
| `execDaemonWindowProcesses` | {'int': 4410} |
| `execDaemonWindowPssKb` | {'int': 4410} |
| `exitWatchPssKb` | {'int': 4410} |
| `kind` | {'str': 4410} |
| `memoryTuning` | {'bool': 4410} |
| `memoryWatchPssKb` | {'int': 4410} |
| `picomPssKb` | {'int': 4410} |
| `playwrightServerPssKb` | {'int': 4410} |
| `playwrightWorkerPssKb` | {'int': 4410} |
| `sandHostPssKb` | {'int': 4410} |
| `sessionSyncPssKb` | {'int': 4410} |
| `storeFusePssKb` | {'int': 4410} |
| `supervisorPssKb` | {'int': 4410} |
| `systemdJournaldPssKb` | {'int': 4410} |
| `systemdOtherPssKb` | {'int': 4410} |
| `trustAnchorsPssKb` | {'int': 4410} |
| `uaGovernorPssKb` | {'int': 4410} |
| `unrecognizedNodeProcesses` | {'int': 4410} |
| `unrecognizedNodePssKb` | {'int': 4410} |
| `unrecognizedOtherPssKb` | {'int': 4410} |
| `webBotAuthPssKb` | {'int': 4410} |
| `websockifyPssKb` | {'int': 4410} |
| `windowRouterPssKb` | {'int': 4410} |
| `x11vncPssKb` | {'int': 4410} |
| `xfcePanelPssKb` | {'int': 4410} |
| `xfwm4PssKb` | {'int': 4410} |
| `xvfbPssKb` | {'int': 4410} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 940} |
| `kind` | {'str': 940} |
| `source` | {'str': 940} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4410 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
