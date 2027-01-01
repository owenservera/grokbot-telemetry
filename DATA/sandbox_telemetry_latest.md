# sandbox_telemetry_parse — 2027-01-01 15:46:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6388752 lines=9128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4121 |
| `process_role_sample` | 4121 |
| `store_fuse_start` | 874 |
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
| `chromeBrowserPssKb` | {'int': 4121} |
| `chromeGpuPssKb` | {'int': 4121} |
| `chromeOtherPssKb` | {'int': 4121} |
| `chromeProcesses` | {'int': 4121} |
| `chromeProfiles` | {'int': 4121} |
| `chromeRendererMaxPssKb` | {'int': 4121} |
| `chromeRendererPssKb` | {'int': 4121} |
| `chromeRenderers` | {'int': 4121} |
| `chromeTabs` | {'int': 4121} |
| `chromeTabsProbedProfiles` | {'int': 4121} |
| `chromeUtilityPssKb` | {'int': 4121} |
| `desktopPssKb` | {'int': 4121} |
| `hostPssKb` | {'int': 4121} |
| `initMode` | {'str': 4121} |
| `kind` | {'str': 4121} |
| `memAvailableKb` | {'int': 4121} |
| `memTotalKb` | {'int': 4121} |
| `memoryTuning` | {'bool': 4121} |
| `otherPssKb` | {'int': 4121} |
| `processes` | {'int': 4121} |
| `pssFallbackProcesses` | {'int': 4121} |
| `pssShmemKb` | {'int': 4121} |
| `shmemKb` | {'int': 4121} |
| `systemdProcesses` | {'int': 4121} |
| `systemdPssKb` | {'int': 4121} |
| `tmpfsDevShmKb` | {'int': 4121} |
| `tmpfsOtherKb` | {'int': 4121} |
| `tmpfsRunKb` | {'int': 4121} |
| `tmpfsRunUserKb` | {'int': 4121} |
| `tmpfsTailnetKb` | {'int': 4121} |
| `tmpfsTotalUsedKb` | {'int': 4121} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4121} |
| `boundedLogPssKb` | {'int': 4121} |
| `boxNodeOtherPssKb` | {'int': 4121} |
| `boxSystemPssKb` | {'int': 4121} |
| `cookiePersistPssKb` | {'int': 4121} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4121} |
| `desktopOtherPssKb` | {'int': 4121} |
| `egressTunnelPssKb` | {'int': 4121} |
| `execDaemonPrimaryPssKb` | {'int': 4121} |
| `execDaemonWindowProcesses` | {'int': 4121} |
| `execDaemonWindowPssKb` | {'int': 4121} |
| `exitWatchPssKb` | {'int': 4121} |
| `kind` | {'str': 4121} |
| `memoryTuning` | {'bool': 4121} |
| `memoryWatchPssKb` | {'int': 4121} |
| `picomPssKb` | {'int': 4121} |
| `playwrightServerPssKb` | {'int': 4121} |
| `playwrightWorkerPssKb` | {'int': 4121} |
| `sandHostPssKb` | {'int': 4121} |
| `sessionSyncPssKb` | {'int': 4121} |
| `storeFusePssKb` | {'int': 4121} |
| `supervisorPssKb` | {'int': 4121} |
| `systemdJournaldPssKb` | {'int': 4121} |
| `systemdOtherPssKb` | {'int': 4121} |
| `trustAnchorsPssKb` | {'int': 4121} |
| `uaGovernorPssKb` | {'int': 4121} |
| `unrecognizedNodeProcesses` | {'int': 4121} |
| `unrecognizedNodePssKb` | {'int': 4121} |
| `unrecognizedOtherPssKb` | {'int': 4121} |
| `webBotAuthPssKb` | {'int': 4121} |
| `websockifyPssKb` | {'int': 4121} |
| `windowRouterPssKb` | {'int': 4121} |
| `x11vncPssKb` | {'int': 4121} |
| `xfcePanelPssKb` | {'int': 4121} |
| `xfwm4PssKb` | {'int': 4121} |
| `xvfbPssKb` | {'int': 4121} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4121 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
