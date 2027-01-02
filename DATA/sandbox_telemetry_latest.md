# sandbox_telemetry_parse — 2027-01-02 03:10:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7128279 lines=10185
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4598 |
| `process_role_sample` | 4598 |
| `store_fuse_start` | 977 |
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
| `chromeBrowserPssKb` | {'int': 4598} |
| `chromeGpuPssKb` | {'int': 4598} |
| `chromeOtherPssKb` | {'int': 4598} |
| `chromeProcesses` | {'int': 4598} |
| `chromeProfiles` | {'int': 4598} |
| `chromeRendererMaxPssKb` | {'int': 4598} |
| `chromeRendererPssKb` | {'int': 4598} |
| `chromeRenderers` | {'int': 4598} |
| `chromeTabs` | {'int': 4598} |
| `chromeTabsProbedProfiles` | {'int': 4598} |
| `chromeUtilityPssKb` | {'int': 4598} |
| `desktopPssKb` | {'int': 4598} |
| `hostPssKb` | {'int': 4598} |
| `initMode` | {'str': 4598} |
| `kind` | {'str': 4598} |
| `memAvailableKb` | {'int': 4598} |
| `memTotalKb` | {'int': 4598} |
| `memoryTuning` | {'bool': 4598} |
| `otherPssKb` | {'int': 4598} |
| `processes` | {'int': 4598} |
| `pssFallbackProcesses` | {'int': 4598} |
| `pssShmemKb` | {'int': 4598} |
| `shmemKb` | {'int': 4598} |
| `systemdProcesses` | {'int': 4598} |
| `systemdPssKb` | {'int': 4598} |
| `tmpfsDevShmKb` | {'int': 4598} |
| `tmpfsOtherKb` | {'int': 4598} |
| `tmpfsRunKb` | {'int': 4598} |
| `tmpfsRunUserKb` | {'int': 4598} |
| `tmpfsTailnetKb` | {'int': 4598} |
| `tmpfsTotalUsedKb` | {'int': 4598} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4598} |
| `boundedLogPssKb` | {'int': 4598} |
| `boxNodeOtherPssKb` | {'int': 4598} |
| `boxSystemPssKb` | {'int': 4598} |
| `cookiePersistPssKb` | {'int': 4598} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4598} |
| `desktopOtherPssKb` | {'int': 4598} |
| `egressTunnelPssKb` | {'int': 4598} |
| `execDaemonPrimaryPssKb` | {'int': 4598} |
| `execDaemonWindowProcesses` | {'int': 4598} |
| `execDaemonWindowPssKb` | {'int': 4598} |
| `exitWatchPssKb` | {'int': 4598} |
| `kind` | {'str': 4598} |
| `memoryTuning` | {'bool': 4598} |
| `memoryWatchPssKb` | {'int': 4598} |
| `picomPssKb` | {'int': 4598} |
| `playwrightServerPssKb` | {'int': 4598} |
| `playwrightWorkerPssKb` | {'int': 4598} |
| `sandHostPssKb` | {'int': 4598} |
| `sessionSyncPssKb` | {'int': 4598} |
| `storeFusePssKb` | {'int': 4598} |
| `supervisorPssKb` | {'int': 4598} |
| `systemdJournaldPssKb` | {'int': 4598} |
| `systemdOtherPssKb` | {'int': 4598} |
| `trustAnchorsPssKb` | {'int': 4598} |
| `uaGovernorPssKb` | {'int': 4598} |
| `unrecognizedNodeProcesses` | {'int': 4598} |
| `unrecognizedNodePssKb` | {'int': 4598} |
| `unrecognizedOtherPssKb` | {'int': 4598} |
| `webBotAuthPssKb` | {'int': 4598} |
| `websockifyPssKb` | {'int': 4598} |
| `windowRouterPssKb` | {'int': 4598} |
| `x11vncPssKb` | {'int': 4598} |
| `xfcePanelPssKb` | {'int': 4598} |
| `xfwm4PssKb` | {'int': 4598} |
| `xvfbPssKb` | {'int': 4598} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 977} |
| `kind` | {'str': 977} |
| `source` | {'str': 977} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4598 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
