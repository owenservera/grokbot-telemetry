# sandbox_telemetry_parse — 2027-01-02 08:13:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7453990 lines=10651
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4808 |
| `process_role_sample` | 4808 |
| `store_fuse_start` | 1023 |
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
| `chromeBrowserPssKb` | {'int': 4808} |
| `chromeGpuPssKb` | {'int': 4808} |
| `chromeOtherPssKb` | {'int': 4808} |
| `chromeProcesses` | {'int': 4808} |
| `chromeProfiles` | {'int': 4808} |
| `chromeRendererMaxPssKb` | {'int': 4808} |
| `chromeRendererPssKb` | {'int': 4808} |
| `chromeRenderers` | {'int': 4808} |
| `chromeTabs` | {'int': 4808} |
| `chromeTabsProbedProfiles` | {'int': 4808} |
| `chromeUtilityPssKb` | {'int': 4808} |
| `desktopPssKb` | {'int': 4808} |
| `hostPssKb` | {'int': 4808} |
| `initMode` | {'str': 4808} |
| `kind` | {'str': 4808} |
| `memAvailableKb` | {'int': 4808} |
| `memTotalKb` | {'int': 4808} |
| `memoryTuning` | {'bool': 4808} |
| `otherPssKb` | {'int': 4808} |
| `processes` | {'int': 4808} |
| `pssFallbackProcesses` | {'int': 4808} |
| `pssShmemKb` | {'int': 4808} |
| `shmemKb` | {'int': 4808} |
| `systemdProcesses` | {'int': 4808} |
| `systemdPssKb` | {'int': 4808} |
| `tmpfsDevShmKb` | {'int': 4808} |
| `tmpfsOtherKb` | {'int': 4808} |
| `tmpfsRunKb` | {'int': 4808} |
| `tmpfsRunUserKb` | {'int': 4808} |
| `tmpfsTailnetKb` | {'int': 4808} |
| `tmpfsTotalUsedKb` | {'int': 4808} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4808} |
| `boundedLogPssKb` | {'int': 4808} |
| `boxNodeOtherPssKb` | {'int': 4808} |
| `boxSystemPssKb` | {'int': 4808} |
| `cookiePersistPssKb` | {'int': 4808} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4808} |
| `desktopOtherPssKb` | {'int': 4808} |
| `egressTunnelPssKb` | {'int': 4808} |
| `execDaemonPrimaryPssKb` | {'int': 4808} |
| `execDaemonWindowProcesses` | {'int': 4808} |
| `execDaemonWindowPssKb` | {'int': 4808} |
| `exitWatchPssKb` | {'int': 4808} |
| `kind` | {'str': 4808} |
| `memoryTuning` | {'bool': 4808} |
| `memoryWatchPssKb` | {'int': 4808} |
| `picomPssKb` | {'int': 4808} |
| `playwrightServerPssKb` | {'int': 4808} |
| `playwrightWorkerPssKb` | {'int': 4808} |
| `sandHostPssKb` | {'int': 4808} |
| `sessionSyncPssKb` | {'int': 4808} |
| `storeFusePssKb` | {'int': 4808} |
| `supervisorPssKb` | {'int': 4808} |
| `systemdJournaldPssKb` | {'int': 4808} |
| `systemdOtherPssKb` | {'int': 4808} |
| `trustAnchorsPssKb` | {'int': 4808} |
| `uaGovernorPssKb` | {'int': 4808} |
| `unrecognizedNodeProcesses` | {'int': 4808} |
| `unrecognizedNodePssKb` | {'int': 4808} |
| `unrecognizedOtherPssKb` | {'int': 4808} |
| `webBotAuthPssKb` | {'int': 4808} |
| `websockifyPssKb` | {'int': 4808} |
| `windowRouterPssKb` | {'int': 4808} |
| `x11vncPssKb` | {'int': 4808} |
| `xfcePanelPssKb` | {'int': 4808} |
| `xfwm4PssKb` | {'int': 4808} |
| `xvfbPssKb` | {'int': 4808} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1023} |
| `kind` | {'str': 1023} |
| `source` | {'str': 1023} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4808 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
