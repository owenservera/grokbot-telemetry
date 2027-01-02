# sandbox_telemetry_parse — 2027-01-02 01:10:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6993472 lines=9993
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4511 |
| `process_role_sample` | 4511 |
| `store_fuse_start` | 959 |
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
| `chromeBrowserPssKb` | {'int': 4511} |
| `chromeGpuPssKb` | {'int': 4511} |
| `chromeOtherPssKb` | {'int': 4511} |
| `chromeProcesses` | {'int': 4511} |
| `chromeProfiles` | {'int': 4511} |
| `chromeRendererMaxPssKb` | {'int': 4511} |
| `chromeRendererPssKb` | {'int': 4511} |
| `chromeRenderers` | {'int': 4511} |
| `chromeTabs` | {'int': 4511} |
| `chromeTabsProbedProfiles` | {'int': 4511} |
| `chromeUtilityPssKb` | {'int': 4511} |
| `desktopPssKb` | {'int': 4511} |
| `hostPssKb` | {'int': 4511} |
| `initMode` | {'str': 4511} |
| `kind` | {'str': 4511} |
| `memAvailableKb` | {'int': 4511} |
| `memTotalKb` | {'int': 4511} |
| `memoryTuning` | {'bool': 4511} |
| `otherPssKb` | {'int': 4511} |
| `processes` | {'int': 4511} |
| `pssFallbackProcesses` | {'int': 4511} |
| `pssShmemKb` | {'int': 4511} |
| `shmemKb` | {'int': 4511} |
| `systemdProcesses` | {'int': 4511} |
| `systemdPssKb` | {'int': 4511} |
| `tmpfsDevShmKb` | {'int': 4511} |
| `tmpfsOtherKb` | {'int': 4511} |
| `tmpfsRunKb` | {'int': 4511} |
| `tmpfsRunUserKb` | {'int': 4511} |
| `tmpfsTailnetKb` | {'int': 4511} |
| `tmpfsTotalUsedKb` | {'int': 4511} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4511} |
| `boundedLogPssKb` | {'int': 4511} |
| `boxNodeOtherPssKb` | {'int': 4511} |
| `boxSystemPssKb` | {'int': 4511} |
| `cookiePersistPssKb` | {'int': 4511} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4511} |
| `desktopOtherPssKb` | {'int': 4511} |
| `egressTunnelPssKb` | {'int': 4511} |
| `execDaemonPrimaryPssKb` | {'int': 4511} |
| `execDaemonWindowProcesses` | {'int': 4511} |
| `execDaemonWindowPssKb` | {'int': 4511} |
| `exitWatchPssKb` | {'int': 4511} |
| `kind` | {'str': 4511} |
| `memoryTuning` | {'bool': 4511} |
| `memoryWatchPssKb` | {'int': 4511} |
| `picomPssKb` | {'int': 4511} |
| `playwrightServerPssKb` | {'int': 4511} |
| `playwrightWorkerPssKb` | {'int': 4511} |
| `sandHostPssKb` | {'int': 4511} |
| `sessionSyncPssKb` | {'int': 4511} |
| `storeFusePssKb` | {'int': 4511} |
| `supervisorPssKb` | {'int': 4511} |
| `systemdJournaldPssKb` | {'int': 4511} |
| `systemdOtherPssKb` | {'int': 4511} |
| `trustAnchorsPssKb` | {'int': 4511} |
| `uaGovernorPssKb` | {'int': 4511} |
| `unrecognizedNodeProcesses` | {'int': 4511} |
| `unrecognizedNodePssKb` | {'int': 4511} |
| `unrecognizedOtherPssKb` | {'int': 4511} |
| `webBotAuthPssKb` | {'int': 4511} |
| `websockifyPssKb` | {'int': 4511} |
| `windowRouterPssKb` | {'int': 4511} |
| `x11vncPssKb` | {'int': 4511} |
| `xfcePanelPssKb` | {'int': 4511} |
| `xfwm4PssKb` | {'int': 4511} |
| `xvfbPssKb` | {'int': 4511} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 959} |
| `kind` | {'str': 959} |
| `source` | {'str': 959} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4511 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
