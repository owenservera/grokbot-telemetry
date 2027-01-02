# sandbox_telemetry_parse — 2027-01-02 02:08:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7061488 lines=10088
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4555 |
| `process_role_sample` | 4555 |
| `store_fuse_start` | 966 |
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
| `chromeBrowserPssKb` | {'int': 4555} |
| `chromeGpuPssKb` | {'int': 4555} |
| `chromeOtherPssKb` | {'int': 4555} |
| `chromeProcesses` | {'int': 4555} |
| `chromeProfiles` | {'int': 4555} |
| `chromeRendererMaxPssKb` | {'int': 4555} |
| `chromeRendererPssKb` | {'int': 4555} |
| `chromeRenderers` | {'int': 4555} |
| `chromeTabs` | {'int': 4555} |
| `chromeTabsProbedProfiles` | {'int': 4555} |
| `chromeUtilityPssKb` | {'int': 4555} |
| `desktopPssKb` | {'int': 4555} |
| `hostPssKb` | {'int': 4555} |
| `initMode` | {'str': 4555} |
| `kind` | {'str': 4555} |
| `memAvailableKb` | {'int': 4555} |
| `memTotalKb` | {'int': 4555} |
| `memoryTuning` | {'bool': 4555} |
| `otherPssKb` | {'int': 4555} |
| `processes` | {'int': 4555} |
| `pssFallbackProcesses` | {'int': 4555} |
| `pssShmemKb` | {'int': 4555} |
| `shmemKb` | {'int': 4555} |
| `systemdProcesses` | {'int': 4555} |
| `systemdPssKb` | {'int': 4555} |
| `tmpfsDevShmKb` | {'int': 4555} |
| `tmpfsOtherKb` | {'int': 4555} |
| `tmpfsRunKb` | {'int': 4555} |
| `tmpfsRunUserKb` | {'int': 4555} |
| `tmpfsTailnetKb` | {'int': 4555} |
| `tmpfsTotalUsedKb` | {'int': 4555} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4555} |
| `boundedLogPssKb` | {'int': 4555} |
| `boxNodeOtherPssKb` | {'int': 4555} |
| `boxSystemPssKb` | {'int': 4555} |
| `cookiePersistPssKb` | {'int': 4555} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4555} |
| `desktopOtherPssKb` | {'int': 4555} |
| `egressTunnelPssKb` | {'int': 4555} |
| `execDaemonPrimaryPssKb` | {'int': 4555} |
| `execDaemonWindowProcesses` | {'int': 4555} |
| `execDaemonWindowPssKb` | {'int': 4555} |
| `exitWatchPssKb` | {'int': 4555} |
| `kind` | {'str': 4555} |
| `memoryTuning` | {'bool': 4555} |
| `memoryWatchPssKb` | {'int': 4555} |
| `picomPssKb` | {'int': 4555} |
| `playwrightServerPssKb` | {'int': 4555} |
| `playwrightWorkerPssKb` | {'int': 4555} |
| `sandHostPssKb` | {'int': 4555} |
| `sessionSyncPssKb` | {'int': 4555} |
| `storeFusePssKb` | {'int': 4555} |
| `supervisorPssKb` | {'int': 4555} |
| `systemdJournaldPssKb` | {'int': 4555} |
| `systemdOtherPssKb` | {'int': 4555} |
| `trustAnchorsPssKb` | {'int': 4555} |
| `uaGovernorPssKb` | {'int': 4555} |
| `unrecognizedNodeProcesses` | {'int': 4555} |
| `unrecognizedNodePssKb` | {'int': 4555} |
| `unrecognizedOtherPssKb` | {'int': 4555} |
| `webBotAuthPssKb` | {'int': 4555} |
| `websockifyPssKb` | {'int': 4555} |
| `windowRouterPssKb` | {'int': 4555} |
| `x11vncPssKb` | {'int': 4555} |
| `xfcePanelPssKb` | {'int': 4555} |
| `xfwm4PssKb` | {'int': 4555} |
| `xvfbPssKb` | {'int': 4555} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 966} |
| `kind` | {'str': 966} |
| `source` | {'str': 966} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4555 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
