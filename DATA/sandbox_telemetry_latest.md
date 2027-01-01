# sandbox_telemetry_parse — 2027-01-01 04:08:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5639243 lines=8048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3638 |
| `process_role_sample` | 3638 |
| `store_fuse_start` | 760 |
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
| `chromeBrowserPssKb` | {'int': 3638} |
| `chromeGpuPssKb` | {'int': 3638} |
| `chromeOtherPssKb` | {'int': 3638} |
| `chromeProcesses` | {'int': 3638} |
| `chromeProfiles` | {'int': 3638} |
| `chromeRendererMaxPssKb` | {'int': 3638} |
| `chromeRendererPssKb` | {'int': 3638} |
| `chromeRenderers` | {'int': 3638} |
| `chromeTabs` | {'int': 3638} |
| `chromeTabsProbedProfiles` | {'int': 3638} |
| `chromeUtilityPssKb` | {'int': 3638} |
| `desktopPssKb` | {'int': 3638} |
| `hostPssKb` | {'int': 3638} |
| `initMode` | {'str': 3638} |
| `kind` | {'str': 3638} |
| `memAvailableKb` | {'int': 3638} |
| `memTotalKb` | {'int': 3638} |
| `memoryTuning` | {'bool': 3638} |
| `otherPssKb` | {'int': 3638} |
| `processes` | {'int': 3638} |
| `pssFallbackProcesses` | {'int': 3638} |
| `pssShmemKb` | {'int': 3638} |
| `shmemKb` | {'int': 3638} |
| `systemdProcesses` | {'int': 3638} |
| `systemdPssKb` | {'int': 3638} |
| `tmpfsDevShmKb` | {'int': 3638} |
| `tmpfsOtherKb` | {'int': 3638} |
| `tmpfsRunKb` | {'int': 3638} |
| `tmpfsRunUserKb` | {'int': 3638} |
| `tmpfsTailnetKb` | {'int': 3638} |
| `tmpfsTotalUsedKb` | {'int': 3638} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3638} |
| `boundedLogPssKb` | {'int': 3638} |
| `boxNodeOtherPssKb` | {'int': 3638} |
| `boxSystemPssKb` | {'int': 3638} |
| `cookiePersistPssKb` | {'int': 3638} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3638} |
| `desktopOtherPssKb` | {'int': 3638} |
| `egressTunnelPssKb` | {'int': 3638} |
| `execDaemonPrimaryPssKb` | {'int': 3638} |
| `execDaemonWindowProcesses` | {'int': 3638} |
| `execDaemonWindowPssKb` | {'int': 3638} |
| `exitWatchPssKb` | {'int': 3638} |
| `kind` | {'str': 3638} |
| `memoryTuning` | {'bool': 3638} |
| `memoryWatchPssKb` | {'int': 3638} |
| `picomPssKb` | {'int': 3638} |
| `playwrightServerPssKb` | {'int': 3638} |
| `playwrightWorkerPssKb` | {'int': 3638} |
| `sandHostPssKb` | {'int': 3638} |
| `sessionSyncPssKb` | {'int': 3638} |
| `storeFusePssKb` | {'int': 3638} |
| `supervisorPssKb` | {'int': 3638} |
| `systemdJournaldPssKb` | {'int': 3638} |
| `systemdOtherPssKb` | {'int': 3638} |
| `trustAnchorsPssKb` | {'int': 3638} |
| `uaGovernorPssKb` | {'int': 3638} |
| `unrecognizedNodeProcesses` | {'int': 3638} |
| `unrecognizedNodePssKb` | {'int': 3638} |
| `unrecognizedOtherPssKb` | {'int': 3638} |
| `webBotAuthPssKb` | {'int': 3638} |
| `websockifyPssKb` | {'int': 3638} |
| `windowRouterPssKb` | {'int': 3638} |
| `x11vncPssKb` | {'int': 3638} |
| `xfcePanelPssKb` | {'int': 3638} |
| `xfwm4PssKb` | {'int': 3638} |
| `xvfbPssKb` | {'int': 3638} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 760} |
| `kind` | {'str': 760} |
| `source` | {'str': 760} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3638 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
