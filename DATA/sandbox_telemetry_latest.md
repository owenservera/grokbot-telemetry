# sandbox_telemetry_parse — 2027-01-02 12:07:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7712674 lines=11018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4975 |
| `process_role_sample` | 4975 |
| `store_fuse_start` | 1056 |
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
| `chromeBrowserPssKb` | {'int': 4975} |
| `chromeGpuPssKb` | {'int': 4975} |
| `chromeOtherPssKb` | {'int': 4975} |
| `chromeProcesses` | {'int': 4975} |
| `chromeProfiles` | {'int': 4975} |
| `chromeRendererMaxPssKb` | {'int': 4975} |
| `chromeRendererPssKb` | {'int': 4975} |
| `chromeRenderers` | {'int': 4975} |
| `chromeTabs` | {'int': 4975} |
| `chromeTabsProbedProfiles` | {'int': 4975} |
| `chromeUtilityPssKb` | {'int': 4975} |
| `desktopPssKb` | {'int': 4975} |
| `hostPssKb` | {'int': 4975} |
| `initMode` | {'str': 4975} |
| `kind` | {'str': 4975} |
| `memAvailableKb` | {'int': 4975} |
| `memTotalKb` | {'int': 4975} |
| `memoryTuning` | {'bool': 4975} |
| `otherPssKb` | {'int': 4975} |
| `processes` | {'int': 4975} |
| `pssFallbackProcesses` | {'int': 4975} |
| `pssShmemKb` | {'int': 4975} |
| `shmemKb` | {'int': 4975} |
| `systemdProcesses` | {'int': 4975} |
| `systemdPssKb` | {'int': 4975} |
| `tmpfsDevShmKb` | {'int': 4975} |
| `tmpfsOtherKb` | {'int': 4975} |
| `tmpfsRunKb` | {'int': 4975} |
| `tmpfsRunUserKb` | {'int': 4975} |
| `tmpfsTailnetKb` | {'int': 4975} |
| `tmpfsTotalUsedKb` | {'int': 4975} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4975} |
| `boundedLogPssKb` | {'int': 4975} |
| `boxNodeOtherPssKb` | {'int': 4975} |
| `boxSystemPssKb` | {'int': 4975} |
| `cookiePersistPssKb` | {'int': 4975} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4975} |
| `desktopOtherPssKb` | {'int': 4975} |
| `egressTunnelPssKb` | {'int': 4975} |
| `execDaemonPrimaryPssKb` | {'int': 4975} |
| `execDaemonWindowProcesses` | {'int': 4975} |
| `execDaemonWindowPssKb` | {'int': 4975} |
| `exitWatchPssKb` | {'int': 4975} |
| `kind` | {'str': 4975} |
| `memoryTuning` | {'bool': 4975} |
| `memoryWatchPssKb` | {'int': 4975} |
| `picomPssKb` | {'int': 4975} |
| `playwrightServerPssKb` | {'int': 4975} |
| `playwrightWorkerPssKb` | {'int': 4975} |
| `sandHostPssKb` | {'int': 4975} |
| `sessionSyncPssKb` | {'int': 4975} |
| `storeFusePssKb` | {'int': 4975} |
| `supervisorPssKb` | {'int': 4975} |
| `systemdJournaldPssKb` | {'int': 4975} |
| `systemdOtherPssKb` | {'int': 4975} |
| `trustAnchorsPssKb` | {'int': 4975} |
| `uaGovernorPssKb` | {'int': 4975} |
| `unrecognizedNodeProcesses` | {'int': 4975} |
| `unrecognizedNodePssKb` | {'int': 4975} |
| `unrecognizedOtherPssKb` | {'int': 4975} |
| `webBotAuthPssKb` | {'int': 4975} |
| `websockifyPssKb` | {'int': 4975} |
| `windowRouterPssKb` | {'int': 4975} |
| `x11vncPssKb` | {'int': 4975} |
| `xfcePanelPssKb` | {'int': 4975} |
| `xfwm4PssKb` | {'int': 4975} |
| `xvfbPssKb` | {'int': 4975} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1056} |
| `kind` | {'str': 1056} |
| `source` | {'str': 1056} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4975 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
