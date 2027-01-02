# sandbox_telemetry_parse — 2027-01-02 01:32:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7018243 lines=10028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4527 |
| `process_role_sample` | 4527 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4527} |
| `chromeGpuPssKb` | {'int': 4527} |
| `chromeOtherPssKb` | {'int': 4527} |
| `chromeProcesses` | {'int': 4527} |
| `chromeProfiles` | {'int': 4527} |
| `chromeRendererMaxPssKb` | {'int': 4527} |
| `chromeRendererPssKb` | {'int': 4527} |
| `chromeRenderers` | {'int': 4527} |
| `chromeTabs` | {'int': 4527} |
| `chromeTabsProbedProfiles` | {'int': 4527} |
| `chromeUtilityPssKb` | {'int': 4527} |
| `desktopPssKb` | {'int': 4527} |
| `hostPssKb` | {'int': 4527} |
| `initMode` | {'str': 4527} |
| `kind` | {'str': 4527} |
| `memAvailableKb` | {'int': 4527} |
| `memTotalKb` | {'int': 4527} |
| `memoryTuning` | {'bool': 4527} |
| `otherPssKb` | {'int': 4527} |
| `processes` | {'int': 4527} |
| `pssFallbackProcesses` | {'int': 4527} |
| `pssShmemKb` | {'int': 4527} |
| `shmemKb` | {'int': 4527} |
| `systemdProcesses` | {'int': 4527} |
| `systemdPssKb` | {'int': 4527} |
| `tmpfsDevShmKb` | {'int': 4527} |
| `tmpfsOtherKb` | {'int': 4527} |
| `tmpfsRunKb` | {'int': 4527} |
| `tmpfsRunUserKb` | {'int': 4527} |
| `tmpfsTailnetKb` | {'int': 4527} |
| `tmpfsTotalUsedKb` | {'int': 4527} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4527} |
| `boundedLogPssKb` | {'int': 4527} |
| `boxNodeOtherPssKb` | {'int': 4527} |
| `boxSystemPssKb` | {'int': 4527} |
| `cookiePersistPssKb` | {'int': 4527} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4527} |
| `desktopOtherPssKb` | {'int': 4527} |
| `egressTunnelPssKb` | {'int': 4527} |
| `execDaemonPrimaryPssKb` | {'int': 4527} |
| `execDaemonWindowProcesses` | {'int': 4527} |
| `execDaemonWindowPssKb` | {'int': 4527} |
| `exitWatchPssKb` | {'int': 4527} |
| `kind` | {'str': 4527} |
| `memoryTuning` | {'bool': 4527} |
| `memoryWatchPssKb` | {'int': 4527} |
| `picomPssKb` | {'int': 4527} |
| `playwrightServerPssKb` | {'int': 4527} |
| `playwrightWorkerPssKb` | {'int': 4527} |
| `sandHostPssKb` | {'int': 4527} |
| `sessionSyncPssKb` | {'int': 4527} |
| `storeFusePssKb` | {'int': 4527} |
| `supervisorPssKb` | {'int': 4527} |
| `systemdJournaldPssKb` | {'int': 4527} |
| `systemdOtherPssKb` | {'int': 4527} |
| `trustAnchorsPssKb` | {'int': 4527} |
| `uaGovernorPssKb` | {'int': 4527} |
| `unrecognizedNodeProcesses` | {'int': 4527} |
| `unrecognizedNodePssKb` | {'int': 4527} |
| `unrecognizedOtherPssKb` | {'int': 4527} |
| `webBotAuthPssKb` | {'int': 4527} |
| `websockifyPssKb` | {'int': 4527} |
| `windowRouterPssKb` | {'int': 4527} |
| `x11vncPssKb` | {'int': 4527} |
| `xfcePanelPssKb` | {'int': 4527} |
| `xfwm4PssKb` | {'int': 4527} |
| `xvfbPssKb` | {'int': 4527} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4527 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
