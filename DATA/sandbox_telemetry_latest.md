# sandbox_telemetry_parse — 2027-01-01 00:45:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5435805 lines=7753
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3507 |
| `process_role_sample` | 3507 |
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
| `chromeBrowserPssKb` | {'int': 3507} |
| `chromeGpuPssKb` | {'int': 3507} |
| `chromeOtherPssKb` | {'int': 3507} |
| `chromeProcesses` | {'int': 3507} |
| `chromeProfiles` | {'int': 3507} |
| `chromeRendererMaxPssKb` | {'int': 3507} |
| `chromeRendererPssKb` | {'int': 3507} |
| `chromeRenderers` | {'int': 3507} |
| `chromeTabs` | {'int': 3507} |
| `chromeTabsProbedProfiles` | {'int': 3507} |
| `chromeUtilityPssKb` | {'int': 3507} |
| `desktopPssKb` | {'int': 3507} |
| `hostPssKb` | {'int': 3507} |
| `initMode` | {'str': 3507} |
| `kind` | {'str': 3507} |
| `memAvailableKb` | {'int': 3507} |
| `memTotalKb` | {'int': 3507} |
| `memoryTuning` | {'bool': 3507} |
| `otherPssKb` | {'int': 3507} |
| `processes` | {'int': 3507} |
| `pssFallbackProcesses` | {'int': 3507} |
| `pssShmemKb` | {'int': 3507} |
| `shmemKb` | {'int': 3507} |
| `systemdProcesses` | {'int': 3507} |
| `systemdPssKb` | {'int': 3507} |
| `tmpfsDevShmKb` | {'int': 3507} |
| `tmpfsOtherKb` | {'int': 3507} |
| `tmpfsRunKb` | {'int': 3507} |
| `tmpfsRunUserKb` | {'int': 3507} |
| `tmpfsTailnetKb` | {'int': 3507} |
| `tmpfsTotalUsedKb` | {'int': 3507} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3507} |
| `boundedLogPssKb` | {'int': 3507} |
| `boxNodeOtherPssKb` | {'int': 3507} |
| `boxSystemPssKb` | {'int': 3507} |
| `cookiePersistPssKb` | {'int': 3507} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3507} |
| `desktopOtherPssKb` | {'int': 3507} |
| `egressTunnelPssKb` | {'int': 3507} |
| `execDaemonPrimaryPssKb` | {'int': 3507} |
| `execDaemonWindowProcesses` | {'int': 3507} |
| `execDaemonWindowPssKb` | {'int': 3507} |
| `exitWatchPssKb` | {'int': 3507} |
| `kind` | {'str': 3507} |
| `memoryTuning` | {'bool': 3507} |
| `memoryWatchPssKb` | {'int': 3507} |
| `picomPssKb` | {'int': 3507} |
| `playwrightServerPssKb` | {'int': 3507} |
| `playwrightWorkerPssKb` | {'int': 3507} |
| `sandHostPssKb` | {'int': 3507} |
| `sessionSyncPssKb` | {'int': 3507} |
| `storeFusePssKb` | {'int': 3507} |
| `supervisorPssKb` | {'int': 3507} |
| `systemdJournaldPssKb` | {'int': 3507} |
| `systemdOtherPssKb` | {'int': 3507} |
| `trustAnchorsPssKb` | {'int': 3507} |
| `uaGovernorPssKb` | {'int': 3507} |
| `unrecognizedNodeProcesses` | {'int': 3507} |
| `unrecognizedNodePssKb` | {'int': 3507} |
| `unrecognizedOtherPssKb` | {'int': 3507} |
| `webBotAuthPssKb` | {'int': 3507} |
| `websockifyPssKb` | {'int': 3507} |
| `windowRouterPssKb` | {'int': 3507} |
| `x11vncPssKb` | {'int': 3507} |
| `xfcePanelPssKb` | {'int': 3507} |
| `xfwm4PssKb` | {'int': 3507} |
| `xvfbPssKb` | {'int': 3507} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 727} |
| `kind` | {'str': 727} |
| `source` | {'str': 727} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3507 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
