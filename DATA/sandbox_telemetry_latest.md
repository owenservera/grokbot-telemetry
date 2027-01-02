# sandbox_telemetry_parse — 2027-01-02 01:00:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6977983 lines=9971
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4501 |
| `process_role_sample` | 4501 |
| `store_fuse_start` | 957 |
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
| `chromeBrowserPssKb` | {'int': 4501} |
| `chromeGpuPssKb` | {'int': 4501} |
| `chromeOtherPssKb` | {'int': 4501} |
| `chromeProcesses` | {'int': 4501} |
| `chromeProfiles` | {'int': 4501} |
| `chromeRendererMaxPssKb` | {'int': 4501} |
| `chromeRendererPssKb` | {'int': 4501} |
| `chromeRenderers` | {'int': 4501} |
| `chromeTabs` | {'int': 4501} |
| `chromeTabsProbedProfiles` | {'int': 4501} |
| `chromeUtilityPssKb` | {'int': 4501} |
| `desktopPssKb` | {'int': 4501} |
| `hostPssKb` | {'int': 4501} |
| `initMode` | {'str': 4501} |
| `kind` | {'str': 4501} |
| `memAvailableKb` | {'int': 4501} |
| `memTotalKb` | {'int': 4501} |
| `memoryTuning` | {'bool': 4501} |
| `otherPssKb` | {'int': 4501} |
| `processes` | {'int': 4501} |
| `pssFallbackProcesses` | {'int': 4501} |
| `pssShmemKb` | {'int': 4501} |
| `shmemKb` | {'int': 4501} |
| `systemdProcesses` | {'int': 4501} |
| `systemdPssKb` | {'int': 4501} |
| `tmpfsDevShmKb` | {'int': 4501} |
| `tmpfsOtherKb` | {'int': 4501} |
| `tmpfsRunKb` | {'int': 4501} |
| `tmpfsRunUserKb` | {'int': 4501} |
| `tmpfsTailnetKb` | {'int': 4501} |
| `tmpfsTotalUsedKb` | {'int': 4501} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4501} |
| `boundedLogPssKb` | {'int': 4501} |
| `boxNodeOtherPssKb` | {'int': 4501} |
| `boxSystemPssKb` | {'int': 4501} |
| `cookiePersistPssKb` | {'int': 4501} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4501} |
| `desktopOtherPssKb` | {'int': 4501} |
| `egressTunnelPssKb` | {'int': 4501} |
| `execDaemonPrimaryPssKb` | {'int': 4501} |
| `execDaemonWindowProcesses` | {'int': 4501} |
| `execDaemonWindowPssKb` | {'int': 4501} |
| `exitWatchPssKb` | {'int': 4501} |
| `kind` | {'str': 4501} |
| `memoryTuning` | {'bool': 4501} |
| `memoryWatchPssKb` | {'int': 4501} |
| `picomPssKb` | {'int': 4501} |
| `playwrightServerPssKb` | {'int': 4501} |
| `playwrightWorkerPssKb` | {'int': 4501} |
| `sandHostPssKb` | {'int': 4501} |
| `sessionSyncPssKb` | {'int': 4501} |
| `storeFusePssKb` | {'int': 4501} |
| `supervisorPssKb` | {'int': 4501} |
| `systemdJournaldPssKb` | {'int': 4501} |
| `systemdOtherPssKb` | {'int': 4501} |
| `trustAnchorsPssKb` | {'int': 4501} |
| `uaGovernorPssKb` | {'int': 4501} |
| `unrecognizedNodeProcesses` | {'int': 4501} |
| `unrecognizedNodePssKb` | {'int': 4501} |
| `unrecognizedOtherPssKb` | {'int': 4501} |
| `webBotAuthPssKb` | {'int': 4501} |
| `websockifyPssKb` | {'int': 4501} |
| `windowRouterPssKb` | {'int': 4501} |
| `x11vncPssKb` | {'int': 4501} |
| `xfcePanelPssKb` | {'int': 4501} |
| `xfwm4PssKb` | {'int': 4501} |
| `xvfbPssKb` | {'int': 4501} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 957} |
| `kind` | {'str': 957} |
| `source` | {'str': 957} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4501 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
