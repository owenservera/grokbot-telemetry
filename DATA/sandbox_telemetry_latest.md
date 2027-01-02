# sandbox_telemetry_parse — 2027-01-02 07:33:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7410522 lines=10588
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4780 |
| `process_role_sample` | 4780 |
| `store_fuse_start` | 1016 |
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
| `chromeBrowserPssKb` | {'int': 4780} |
| `chromeGpuPssKb` | {'int': 4780} |
| `chromeOtherPssKb` | {'int': 4780} |
| `chromeProcesses` | {'int': 4780} |
| `chromeProfiles` | {'int': 4780} |
| `chromeRendererMaxPssKb` | {'int': 4780} |
| `chromeRendererPssKb` | {'int': 4780} |
| `chromeRenderers` | {'int': 4780} |
| `chromeTabs` | {'int': 4780} |
| `chromeTabsProbedProfiles` | {'int': 4780} |
| `chromeUtilityPssKb` | {'int': 4780} |
| `desktopPssKb` | {'int': 4780} |
| `hostPssKb` | {'int': 4780} |
| `initMode` | {'str': 4780} |
| `kind` | {'str': 4780} |
| `memAvailableKb` | {'int': 4780} |
| `memTotalKb` | {'int': 4780} |
| `memoryTuning` | {'bool': 4780} |
| `otherPssKb` | {'int': 4780} |
| `processes` | {'int': 4780} |
| `pssFallbackProcesses` | {'int': 4780} |
| `pssShmemKb` | {'int': 4780} |
| `shmemKb` | {'int': 4780} |
| `systemdProcesses` | {'int': 4780} |
| `systemdPssKb` | {'int': 4780} |
| `tmpfsDevShmKb` | {'int': 4780} |
| `tmpfsOtherKb` | {'int': 4780} |
| `tmpfsRunKb` | {'int': 4780} |
| `tmpfsRunUserKb` | {'int': 4780} |
| `tmpfsTailnetKb` | {'int': 4780} |
| `tmpfsTotalUsedKb` | {'int': 4780} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4780} |
| `boundedLogPssKb` | {'int': 4780} |
| `boxNodeOtherPssKb` | {'int': 4780} |
| `boxSystemPssKb` | {'int': 4780} |
| `cookiePersistPssKb` | {'int': 4780} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4780} |
| `desktopOtherPssKb` | {'int': 4780} |
| `egressTunnelPssKb` | {'int': 4780} |
| `execDaemonPrimaryPssKb` | {'int': 4780} |
| `execDaemonWindowProcesses` | {'int': 4780} |
| `execDaemonWindowPssKb` | {'int': 4780} |
| `exitWatchPssKb` | {'int': 4780} |
| `kind` | {'str': 4780} |
| `memoryTuning` | {'bool': 4780} |
| `memoryWatchPssKb` | {'int': 4780} |
| `picomPssKb` | {'int': 4780} |
| `playwrightServerPssKb` | {'int': 4780} |
| `playwrightWorkerPssKb` | {'int': 4780} |
| `sandHostPssKb` | {'int': 4780} |
| `sessionSyncPssKb` | {'int': 4780} |
| `storeFusePssKb` | {'int': 4780} |
| `supervisorPssKb` | {'int': 4780} |
| `systemdJournaldPssKb` | {'int': 4780} |
| `systemdOtherPssKb` | {'int': 4780} |
| `trustAnchorsPssKb` | {'int': 4780} |
| `uaGovernorPssKb` | {'int': 4780} |
| `unrecognizedNodeProcesses` | {'int': 4780} |
| `unrecognizedNodePssKb` | {'int': 4780} |
| `unrecognizedOtherPssKb` | {'int': 4780} |
| `webBotAuthPssKb` | {'int': 4780} |
| `websockifyPssKb` | {'int': 4780} |
| `windowRouterPssKb` | {'int': 4780} |
| `x11vncPssKb` | {'int': 4780} |
| `xfcePanelPssKb` | {'int': 4780} |
| `xfwm4PssKb` | {'int': 4780} |
| `xvfbPssKb` | {'int': 4780} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1016} |
| `kind` | {'str': 1016} |
| `source` | {'str': 1016} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4780 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
