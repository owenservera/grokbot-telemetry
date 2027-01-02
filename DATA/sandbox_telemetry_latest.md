# sandbox_telemetry_parse — 2027-01-02 05:45:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7295747 lines=10424
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4706 |
| `process_role_sample` | 4706 |
| `store_fuse_start` | 1000 |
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
| `chromeBrowserPssKb` | {'int': 4706} |
| `chromeGpuPssKb` | {'int': 4706} |
| `chromeOtherPssKb` | {'int': 4706} |
| `chromeProcesses` | {'int': 4706} |
| `chromeProfiles` | {'int': 4706} |
| `chromeRendererMaxPssKb` | {'int': 4706} |
| `chromeRendererPssKb` | {'int': 4706} |
| `chromeRenderers` | {'int': 4706} |
| `chromeTabs` | {'int': 4706} |
| `chromeTabsProbedProfiles` | {'int': 4706} |
| `chromeUtilityPssKb` | {'int': 4706} |
| `desktopPssKb` | {'int': 4706} |
| `hostPssKb` | {'int': 4706} |
| `initMode` | {'str': 4706} |
| `kind` | {'str': 4706} |
| `memAvailableKb` | {'int': 4706} |
| `memTotalKb` | {'int': 4706} |
| `memoryTuning` | {'bool': 4706} |
| `otherPssKb` | {'int': 4706} |
| `processes` | {'int': 4706} |
| `pssFallbackProcesses` | {'int': 4706} |
| `pssShmemKb` | {'int': 4706} |
| `shmemKb` | {'int': 4706} |
| `systemdProcesses` | {'int': 4706} |
| `systemdPssKb` | {'int': 4706} |
| `tmpfsDevShmKb` | {'int': 4706} |
| `tmpfsOtherKb` | {'int': 4706} |
| `tmpfsRunKb` | {'int': 4706} |
| `tmpfsRunUserKb` | {'int': 4706} |
| `tmpfsTailnetKb` | {'int': 4706} |
| `tmpfsTotalUsedKb` | {'int': 4706} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4706} |
| `boundedLogPssKb` | {'int': 4706} |
| `boxNodeOtherPssKb` | {'int': 4706} |
| `boxSystemPssKb` | {'int': 4706} |
| `cookiePersistPssKb` | {'int': 4706} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4706} |
| `desktopOtherPssKb` | {'int': 4706} |
| `egressTunnelPssKb` | {'int': 4706} |
| `execDaemonPrimaryPssKb` | {'int': 4706} |
| `execDaemonWindowProcesses` | {'int': 4706} |
| `execDaemonWindowPssKb` | {'int': 4706} |
| `exitWatchPssKb` | {'int': 4706} |
| `kind` | {'str': 4706} |
| `memoryTuning` | {'bool': 4706} |
| `memoryWatchPssKb` | {'int': 4706} |
| `picomPssKb` | {'int': 4706} |
| `playwrightServerPssKb` | {'int': 4706} |
| `playwrightWorkerPssKb` | {'int': 4706} |
| `sandHostPssKb` | {'int': 4706} |
| `sessionSyncPssKb` | {'int': 4706} |
| `storeFusePssKb` | {'int': 4706} |
| `supervisorPssKb` | {'int': 4706} |
| `systemdJournaldPssKb` | {'int': 4706} |
| `systemdOtherPssKb` | {'int': 4706} |
| `trustAnchorsPssKb` | {'int': 4706} |
| `uaGovernorPssKb` | {'int': 4706} |
| `unrecognizedNodeProcesses` | {'int': 4706} |
| `unrecognizedNodePssKb` | {'int': 4706} |
| `unrecognizedOtherPssKb` | {'int': 4706} |
| `webBotAuthPssKb` | {'int': 4706} |
| `websockifyPssKb` | {'int': 4706} |
| `windowRouterPssKb` | {'int': 4706} |
| `x11vncPssKb` | {'int': 4706} |
| `xfcePanelPssKb` | {'int': 4706} |
| `xfwm4PssKb` | {'int': 4706} |
| `xvfbPssKb` | {'int': 4706} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1000} |
| `kind` | {'str': 1000} |
| `source` | {'str': 1000} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4706 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
