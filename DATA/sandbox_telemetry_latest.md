# sandbox_telemetry_parse — 2027-01-01 00:44:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5434272 lines=7751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3506 |
| `process_role_sample` | 3506 |
| `store_fuse_start` | 727 |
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
| `chromeBrowserPssKb` | {'int': 3506} |
| `chromeGpuPssKb` | {'int': 3506} |
| `chromeOtherPssKb` | {'int': 3506} |
| `chromeProcesses` | {'int': 3506} |
| `chromeProfiles` | {'int': 3506} |
| `chromeRendererMaxPssKb` | {'int': 3506} |
| `chromeRendererPssKb` | {'int': 3506} |
| `chromeRenderers` | {'int': 3506} |
| `chromeTabs` | {'int': 3506} |
| `chromeTabsProbedProfiles` | {'int': 3506} |
| `chromeUtilityPssKb` | {'int': 3506} |
| `desktopPssKb` | {'int': 3506} |
| `hostPssKb` | {'int': 3506} |
| `initMode` | {'str': 3506} |
| `kind` | {'str': 3506} |
| `memAvailableKb` | {'int': 3506} |
| `memTotalKb` | {'int': 3506} |
| `memoryTuning` | {'bool': 3506} |
| `otherPssKb` | {'int': 3506} |
| `processes` | {'int': 3506} |
| `pssFallbackProcesses` | {'int': 3506} |
| `pssShmemKb` | {'int': 3506} |
| `shmemKb` | {'int': 3506} |
| `systemdProcesses` | {'int': 3506} |
| `systemdPssKb` | {'int': 3506} |
| `tmpfsDevShmKb` | {'int': 3506} |
| `tmpfsOtherKb` | {'int': 3506} |
| `tmpfsRunKb` | {'int': 3506} |
| `tmpfsRunUserKb` | {'int': 3506} |
| `tmpfsTailnetKb` | {'int': 3506} |
| `tmpfsTotalUsedKb` | {'int': 3506} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3506} |
| `boundedLogPssKb` | {'int': 3506} |
| `boxNodeOtherPssKb` | {'int': 3506} |
| `boxSystemPssKb` | {'int': 3506} |
| `cookiePersistPssKb` | {'int': 3506} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3506} |
| `desktopOtherPssKb` | {'int': 3506} |
| `egressTunnelPssKb` | {'int': 3506} |
| `execDaemonPrimaryPssKb` | {'int': 3506} |
| `execDaemonWindowProcesses` | {'int': 3506} |
| `execDaemonWindowPssKb` | {'int': 3506} |
| `exitWatchPssKb` | {'int': 3506} |
| `kind` | {'str': 3506} |
| `memoryTuning` | {'bool': 3506} |
| `memoryWatchPssKb` | {'int': 3506} |
| `picomPssKb` | {'int': 3506} |
| `playwrightServerPssKb` | {'int': 3506} |
| `playwrightWorkerPssKb` | {'int': 3506} |
| `sandHostPssKb` | {'int': 3506} |
| `sessionSyncPssKb` | {'int': 3506} |
| `storeFusePssKb` | {'int': 3506} |
| `supervisorPssKb` | {'int': 3506} |
| `systemdJournaldPssKb` | {'int': 3506} |
| `systemdOtherPssKb` | {'int': 3506} |
| `trustAnchorsPssKb` | {'int': 3506} |
| `uaGovernorPssKb` | {'int': 3506} |
| `unrecognizedNodeProcesses` | {'int': 3506} |
| `unrecognizedNodePssKb` | {'int': 3506} |
| `unrecognizedOtherPssKb` | {'int': 3506} |
| `webBotAuthPssKb` | {'int': 3506} |
| `websockifyPssKb` | {'int': 3506} |
| `windowRouterPssKb` | {'int': 3506} |
| `x11vncPssKb` | {'int': 3506} |
| `xfcePanelPssKb` | {'int': 3506} |
| `xfwm4PssKb` | {'int': 3506} |
| `xvfbPssKb` | {'int': 3506} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 727} |
| `kind` | {'str': 727} |
| `source` | {'str': 727} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3506 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
