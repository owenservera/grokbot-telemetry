# sandbox_telemetry_parse — 2027-01-01 23:08:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6855787 lines=9800
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4422 |
| `process_role_sample` | 4422 |
| `store_fuse_start` | 944 |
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
| `chromeBrowserPssKb` | {'int': 4422} |
| `chromeGpuPssKb` | {'int': 4422} |
| `chromeOtherPssKb` | {'int': 4422} |
| `chromeProcesses` | {'int': 4422} |
| `chromeProfiles` | {'int': 4422} |
| `chromeRendererMaxPssKb` | {'int': 4422} |
| `chromeRendererPssKb` | {'int': 4422} |
| `chromeRenderers` | {'int': 4422} |
| `chromeTabs` | {'int': 4422} |
| `chromeTabsProbedProfiles` | {'int': 4422} |
| `chromeUtilityPssKb` | {'int': 4422} |
| `desktopPssKb` | {'int': 4422} |
| `hostPssKb` | {'int': 4422} |
| `initMode` | {'str': 4422} |
| `kind` | {'str': 4422} |
| `memAvailableKb` | {'int': 4422} |
| `memTotalKb` | {'int': 4422} |
| `memoryTuning` | {'bool': 4422} |
| `otherPssKb` | {'int': 4422} |
| `processes` | {'int': 4422} |
| `pssFallbackProcesses` | {'int': 4422} |
| `pssShmemKb` | {'int': 4422} |
| `shmemKb` | {'int': 4422} |
| `systemdProcesses` | {'int': 4422} |
| `systemdPssKb` | {'int': 4422} |
| `tmpfsDevShmKb` | {'int': 4422} |
| `tmpfsOtherKb` | {'int': 4422} |
| `tmpfsRunKb` | {'int': 4422} |
| `tmpfsRunUserKb` | {'int': 4422} |
| `tmpfsTailnetKb` | {'int': 4422} |
| `tmpfsTotalUsedKb` | {'int': 4422} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4422} |
| `boundedLogPssKb` | {'int': 4422} |
| `boxNodeOtherPssKb` | {'int': 4422} |
| `boxSystemPssKb` | {'int': 4422} |
| `cookiePersistPssKb` | {'int': 4422} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4422} |
| `desktopOtherPssKb` | {'int': 4422} |
| `egressTunnelPssKb` | {'int': 4422} |
| `execDaemonPrimaryPssKb` | {'int': 4422} |
| `execDaemonWindowProcesses` | {'int': 4422} |
| `execDaemonWindowPssKb` | {'int': 4422} |
| `exitWatchPssKb` | {'int': 4422} |
| `kind` | {'str': 4422} |
| `memoryTuning` | {'bool': 4422} |
| `memoryWatchPssKb` | {'int': 4422} |
| `picomPssKb` | {'int': 4422} |
| `playwrightServerPssKb` | {'int': 4422} |
| `playwrightWorkerPssKb` | {'int': 4422} |
| `sandHostPssKb` | {'int': 4422} |
| `sessionSyncPssKb` | {'int': 4422} |
| `storeFusePssKb` | {'int': 4422} |
| `supervisorPssKb` | {'int': 4422} |
| `systemdJournaldPssKb` | {'int': 4422} |
| `systemdOtherPssKb` | {'int': 4422} |
| `trustAnchorsPssKb` | {'int': 4422} |
| `uaGovernorPssKb` | {'int': 4422} |
| `unrecognizedNodeProcesses` | {'int': 4422} |
| `unrecognizedNodePssKb` | {'int': 4422} |
| `unrecognizedOtherPssKb` | {'int': 4422} |
| `webBotAuthPssKb` | {'int': 4422} |
| `websockifyPssKb` | {'int': 4422} |
| `windowRouterPssKb` | {'int': 4422} |
| `x11vncPssKb` | {'int': 4422} |
| `xfcePanelPssKb` | {'int': 4422} |
| `xfwm4PssKb` | {'int': 4422} |
| `xvfbPssKb` | {'int': 4422} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 944} |
| `kind` | {'str': 944} |
| `source` | {'str': 944} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4422 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
