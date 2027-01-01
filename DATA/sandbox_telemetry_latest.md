# sandbox_telemetry_parse — 2027-01-01 04:27:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5662568 lines=8082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3653 |
| `process_role_sample` | 3653 |
| `store_fuse_start` | 764 |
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
| `chromeBrowserPssKb` | {'int': 3653} |
| `chromeGpuPssKb` | {'int': 3653} |
| `chromeOtherPssKb` | {'int': 3653} |
| `chromeProcesses` | {'int': 3653} |
| `chromeProfiles` | {'int': 3653} |
| `chromeRendererMaxPssKb` | {'int': 3653} |
| `chromeRendererPssKb` | {'int': 3653} |
| `chromeRenderers` | {'int': 3653} |
| `chromeTabs` | {'int': 3653} |
| `chromeTabsProbedProfiles` | {'int': 3653} |
| `chromeUtilityPssKb` | {'int': 3653} |
| `desktopPssKb` | {'int': 3653} |
| `hostPssKb` | {'int': 3653} |
| `initMode` | {'str': 3653} |
| `kind` | {'str': 3653} |
| `memAvailableKb` | {'int': 3653} |
| `memTotalKb` | {'int': 3653} |
| `memoryTuning` | {'bool': 3653} |
| `otherPssKb` | {'int': 3653} |
| `processes` | {'int': 3653} |
| `pssFallbackProcesses` | {'int': 3653} |
| `pssShmemKb` | {'int': 3653} |
| `shmemKb` | {'int': 3653} |
| `systemdProcesses` | {'int': 3653} |
| `systemdPssKb` | {'int': 3653} |
| `tmpfsDevShmKb` | {'int': 3653} |
| `tmpfsOtherKb` | {'int': 3653} |
| `tmpfsRunKb` | {'int': 3653} |
| `tmpfsRunUserKb` | {'int': 3653} |
| `tmpfsTailnetKb` | {'int': 3653} |
| `tmpfsTotalUsedKb` | {'int': 3653} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3653} |
| `boundedLogPssKb` | {'int': 3653} |
| `boxNodeOtherPssKb` | {'int': 3653} |
| `boxSystemPssKb` | {'int': 3653} |
| `cookiePersistPssKb` | {'int': 3653} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3653} |
| `desktopOtherPssKb` | {'int': 3653} |
| `egressTunnelPssKb` | {'int': 3653} |
| `execDaemonPrimaryPssKb` | {'int': 3653} |
| `execDaemonWindowProcesses` | {'int': 3653} |
| `execDaemonWindowPssKb` | {'int': 3653} |
| `exitWatchPssKb` | {'int': 3653} |
| `kind` | {'str': 3653} |
| `memoryTuning` | {'bool': 3653} |
| `memoryWatchPssKb` | {'int': 3653} |
| `picomPssKb` | {'int': 3653} |
| `playwrightServerPssKb` | {'int': 3653} |
| `playwrightWorkerPssKb` | {'int': 3653} |
| `sandHostPssKb` | {'int': 3653} |
| `sessionSyncPssKb` | {'int': 3653} |
| `storeFusePssKb` | {'int': 3653} |
| `supervisorPssKb` | {'int': 3653} |
| `systemdJournaldPssKb` | {'int': 3653} |
| `systemdOtherPssKb` | {'int': 3653} |
| `trustAnchorsPssKb` | {'int': 3653} |
| `uaGovernorPssKb` | {'int': 3653} |
| `unrecognizedNodeProcesses` | {'int': 3653} |
| `unrecognizedNodePssKb` | {'int': 3653} |
| `unrecognizedOtherPssKb` | {'int': 3653} |
| `webBotAuthPssKb` | {'int': 3653} |
| `websockifyPssKb` | {'int': 3653} |
| `windowRouterPssKb` | {'int': 3653} |
| `x11vncPssKb` | {'int': 3653} |
| `xfcePanelPssKb` | {'int': 3653} |
| `xfwm4PssKb` | {'int': 3653} |
| `xvfbPssKb` | {'int': 3653} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 764} |
| `kind` | {'str': 764} |
| `source` | {'str': 764} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3653 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
