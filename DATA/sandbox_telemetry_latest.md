# sandbox_telemetry_parse — 2027-01-02 03:33:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7149987 lines=10216
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4612 |
| `process_role_sample` | 4612 |
| `store_fuse_start` | 980 |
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
| `chromeBrowserPssKb` | {'int': 4612} |
| `chromeGpuPssKb` | {'int': 4612} |
| `chromeOtherPssKb` | {'int': 4612} |
| `chromeProcesses` | {'int': 4612} |
| `chromeProfiles` | {'int': 4612} |
| `chromeRendererMaxPssKb` | {'int': 4612} |
| `chromeRendererPssKb` | {'int': 4612} |
| `chromeRenderers` | {'int': 4612} |
| `chromeTabs` | {'int': 4612} |
| `chromeTabsProbedProfiles` | {'int': 4612} |
| `chromeUtilityPssKb` | {'int': 4612} |
| `desktopPssKb` | {'int': 4612} |
| `hostPssKb` | {'int': 4612} |
| `initMode` | {'str': 4612} |
| `kind` | {'str': 4612} |
| `memAvailableKb` | {'int': 4612} |
| `memTotalKb` | {'int': 4612} |
| `memoryTuning` | {'bool': 4612} |
| `otherPssKb` | {'int': 4612} |
| `processes` | {'int': 4612} |
| `pssFallbackProcesses` | {'int': 4612} |
| `pssShmemKb` | {'int': 4612} |
| `shmemKb` | {'int': 4612} |
| `systemdProcesses` | {'int': 4612} |
| `systemdPssKb` | {'int': 4612} |
| `tmpfsDevShmKb` | {'int': 4612} |
| `tmpfsOtherKb` | {'int': 4612} |
| `tmpfsRunKb` | {'int': 4612} |
| `tmpfsRunUserKb` | {'int': 4612} |
| `tmpfsTailnetKb` | {'int': 4612} |
| `tmpfsTotalUsedKb` | {'int': 4612} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4612} |
| `boundedLogPssKb` | {'int': 4612} |
| `boxNodeOtherPssKb` | {'int': 4612} |
| `boxSystemPssKb` | {'int': 4612} |
| `cookiePersistPssKb` | {'int': 4612} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4612} |
| `desktopOtherPssKb` | {'int': 4612} |
| `egressTunnelPssKb` | {'int': 4612} |
| `execDaemonPrimaryPssKb` | {'int': 4612} |
| `execDaemonWindowProcesses` | {'int': 4612} |
| `execDaemonWindowPssKb` | {'int': 4612} |
| `exitWatchPssKb` | {'int': 4612} |
| `kind` | {'str': 4612} |
| `memoryTuning` | {'bool': 4612} |
| `memoryWatchPssKb` | {'int': 4612} |
| `picomPssKb` | {'int': 4612} |
| `playwrightServerPssKb` | {'int': 4612} |
| `playwrightWorkerPssKb` | {'int': 4612} |
| `sandHostPssKb` | {'int': 4612} |
| `sessionSyncPssKb` | {'int': 4612} |
| `storeFusePssKb` | {'int': 4612} |
| `supervisorPssKb` | {'int': 4612} |
| `systemdJournaldPssKb` | {'int': 4612} |
| `systemdOtherPssKb` | {'int': 4612} |
| `trustAnchorsPssKb` | {'int': 4612} |
| `uaGovernorPssKb` | {'int': 4612} |
| `unrecognizedNodeProcesses` | {'int': 4612} |
| `unrecognizedNodePssKb` | {'int': 4612} |
| `unrecognizedOtherPssKb` | {'int': 4612} |
| `webBotAuthPssKb` | {'int': 4612} |
| `websockifyPssKb` | {'int': 4612} |
| `windowRouterPssKb` | {'int': 4612} |
| `x11vncPssKb` | {'int': 4612} |
| `xfcePanelPssKb` | {'int': 4612} |
| `xfwm4PssKb` | {'int': 4612} |
| `xvfbPssKb` | {'int': 4612} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 980} |
| `kind` | {'str': 980} |
| `source` | {'str': 980} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4612 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
