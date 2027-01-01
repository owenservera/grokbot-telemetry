# sandbox_telemetry_parse — 2027-01-01 18:30:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6570444 lines=9391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4238 |
| `process_role_sample` | 4238 |
| `store_fuse_start` | 903 |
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
| `chromeBrowserPssKb` | {'int': 4238} |
| `chromeGpuPssKb` | {'int': 4238} |
| `chromeOtherPssKb` | {'int': 4238} |
| `chromeProcesses` | {'int': 4238} |
| `chromeProfiles` | {'int': 4238} |
| `chromeRendererMaxPssKb` | {'int': 4238} |
| `chromeRendererPssKb` | {'int': 4238} |
| `chromeRenderers` | {'int': 4238} |
| `chromeTabs` | {'int': 4238} |
| `chromeTabsProbedProfiles` | {'int': 4238} |
| `chromeUtilityPssKb` | {'int': 4238} |
| `desktopPssKb` | {'int': 4238} |
| `hostPssKb` | {'int': 4238} |
| `initMode` | {'str': 4238} |
| `kind` | {'str': 4238} |
| `memAvailableKb` | {'int': 4238} |
| `memTotalKb` | {'int': 4238} |
| `memoryTuning` | {'bool': 4238} |
| `otherPssKb` | {'int': 4238} |
| `processes` | {'int': 4238} |
| `pssFallbackProcesses` | {'int': 4238} |
| `pssShmemKb` | {'int': 4238} |
| `shmemKb` | {'int': 4238} |
| `systemdProcesses` | {'int': 4238} |
| `systemdPssKb` | {'int': 4238} |
| `tmpfsDevShmKb` | {'int': 4238} |
| `tmpfsOtherKb` | {'int': 4238} |
| `tmpfsRunKb` | {'int': 4238} |
| `tmpfsRunUserKb` | {'int': 4238} |
| `tmpfsTailnetKb` | {'int': 4238} |
| `tmpfsTotalUsedKb` | {'int': 4238} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4238} |
| `boundedLogPssKb` | {'int': 4238} |
| `boxNodeOtherPssKb` | {'int': 4238} |
| `boxSystemPssKb` | {'int': 4238} |
| `cookiePersistPssKb` | {'int': 4238} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4238} |
| `desktopOtherPssKb` | {'int': 4238} |
| `egressTunnelPssKb` | {'int': 4238} |
| `execDaemonPrimaryPssKb` | {'int': 4238} |
| `execDaemonWindowProcesses` | {'int': 4238} |
| `execDaemonWindowPssKb` | {'int': 4238} |
| `exitWatchPssKb` | {'int': 4238} |
| `kind` | {'str': 4238} |
| `memoryTuning` | {'bool': 4238} |
| `memoryWatchPssKb` | {'int': 4238} |
| `picomPssKb` | {'int': 4238} |
| `playwrightServerPssKb` | {'int': 4238} |
| `playwrightWorkerPssKb` | {'int': 4238} |
| `sandHostPssKb` | {'int': 4238} |
| `sessionSyncPssKb` | {'int': 4238} |
| `storeFusePssKb` | {'int': 4238} |
| `supervisorPssKb` | {'int': 4238} |
| `systemdJournaldPssKb` | {'int': 4238} |
| `systemdOtherPssKb` | {'int': 4238} |
| `trustAnchorsPssKb` | {'int': 4238} |
| `uaGovernorPssKb` | {'int': 4238} |
| `unrecognizedNodeProcesses` | {'int': 4238} |
| `unrecognizedNodePssKb` | {'int': 4238} |
| `unrecognizedOtherPssKb` | {'int': 4238} |
| `webBotAuthPssKb` | {'int': 4238} |
| `websockifyPssKb` | {'int': 4238} |
| `windowRouterPssKb` | {'int': 4238} |
| `x11vncPssKb` | {'int': 4238} |
| `xfcePanelPssKb` | {'int': 4238} |
| `xfwm4PssKb` | {'int': 4238} |
| `xvfbPssKb` | {'int': 4238} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 903} |
| `kind` | {'str': 903} |
| `source` | {'str': 903} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4238 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
