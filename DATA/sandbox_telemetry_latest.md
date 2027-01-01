# sandbox_telemetry_parse — 2027-01-01 02:49:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5557093 lines=7931
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3585 |
| `process_role_sample` | 3585 |
| `store_fuse_start` | 749 |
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
| `chromeBrowserPssKb` | {'int': 3585} |
| `chromeGpuPssKb` | {'int': 3585} |
| `chromeOtherPssKb` | {'int': 3585} |
| `chromeProcesses` | {'int': 3585} |
| `chromeProfiles` | {'int': 3585} |
| `chromeRendererMaxPssKb` | {'int': 3585} |
| `chromeRendererPssKb` | {'int': 3585} |
| `chromeRenderers` | {'int': 3585} |
| `chromeTabs` | {'int': 3585} |
| `chromeTabsProbedProfiles` | {'int': 3585} |
| `chromeUtilityPssKb` | {'int': 3585} |
| `desktopPssKb` | {'int': 3585} |
| `hostPssKb` | {'int': 3585} |
| `initMode` | {'str': 3585} |
| `kind` | {'str': 3585} |
| `memAvailableKb` | {'int': 3585} |
| `memTotalKb` | {'int': 3585} |
| `memoryTuning` | {'bool': 3585} |
| `otherPssKb` | {'int': 3585} |
| `processes` | {'int': 3585} |
| `pssFallbackProcesses` | {'int': 3585} |
| `pssShmemKb` | {'int': 3585} |
| `shmemKb` | {'int': 3585} |
| `systemdProcesses` | {'int': 3585} |
| `systemdPssKb` | {'int': 3585} |
| `tmpfsDevShmKb` | {'int': 3585} |
| `tmpfsOtherKb` | {'int': 3585} |
| `tmpfsRunKb` | {'int': 3585} |
| `tmpfsRunUserKb` | {'int': 3585} |
| `tmpfsTailnetKb` | {'int': 3585} |
| `tmpfsTotalUsedKb` | {'int': 3585} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3585} |
| `boundedLogPssKb` | {'int': 3585} |
| `boxNodeOtherPssKb` | {'int': 3585} |
| `boxSystemPssKb` | {'int': 3585} |
| `cookiePersistPssKb` | {'int': 3585} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3585} |
| `desktopOtherPssKb` | {'int': 3585} |
| `egressTunnelPssKb` | {'int': 3585} |
| `execDaemonPrimaryPssKb` | {'int': 3585} |
| `execDaemonWindowProcesses` | {'int': 3585} |
| `execDaemonWindowPssKb` | {'int': 3585} |
| `exitWatchPssKb` | {'int': 3585} |
| `kind` | {'str': 3585} |
| `memoryTuning` | {'bool': 3585} |
| `memoryWatchPssKb` | {'int': 3585} |
| `picomPssKb` | {'int': 3585} |
| `playwrightServerPssKb` | {'int': 3585} |
| `playwrightWorkerPssKb` | {'int': 3585} |
| `sandHostPssKb` | {'int': 3585} |
| `sessionSyncPssKb` | {'int': 3585} |
| `storeFusePssKb` | {'int': 3585} |
| `supervisorPssKb` | {'int': 3585} |
| `systemdJournaldPssKb` | {'int': 3585} |
| `systemdOtherPssKb` | {'int': 3585} |
| `trustAnchorsPssKb` | {'int': 3585} |
| `uaGovernorPssKb` | {'int': 3585} |
| `unrecognizedNodeProcesses` | {'int': 3585} |
| `unrecognizedNodePssKb` | {'int': 3585} |
| `unrecognizedOtherPssKb` | {'int': 3585} |
| `webBotAuthPssKb` | {'int': 3585} |
| `websockifyPssKb` | {'int': 3585} |
| `windowRouterPssKb` | {'int': 3585} |
| `x11vncPssKb` | {'int': 3585} |
| `xfcePanelPssKb` | {'int': 3585} |
| `xfwm4PssKb` | {'int': 3585} |
| `xvfbPssKb` | {'int': 3585} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 749} |
| `kind` | {'str': 749} |
| `source` | {'str': 749} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3585 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
