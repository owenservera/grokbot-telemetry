# sandbox_telemetry_parse — 2027-01-02 04:30:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7213502 lines=10306
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4653 |
| `process_role_sample` | 4653 |
| `store_fuse_start` | 988 |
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
| `chromeBrowserPssKb` | {'int': 4653} |
| `chromeGpuPssKb` | {'int': 4653} |
| `chromeOtherPssKb` | {'int': 4653} |
| `chromeProcesses` | {'int': 4653} |
| `chromeProfiles` | {'int': 4653} |
| `chromeRendererMaxPssKb` | {'int': 4653} |
| `chromeRendererPssKb` | {'int': 4653} |
| `chromeRenderers` | {'int': 4653} |
| `chromeTabs` | {'int': 4653} |
| `chromeTabsProbedProfiles` | {'int': 4653} |
| `chromeUtilityPssKb` | {'int': 4653} |
| `desktopPssKb` | {'int': 4653} |
| `hostPssKb` | {'int': 4653} |
| `initMode` | {'str': 4653} |
| `kind` | {'str': 4653} |
| `memAvailableKb` | {'int': 4653} |
| `memTotalKb` | {'int': 4653} |
| `memoryTuning` | {'bool': 4653} |
| `otherPssKb` | {'int': 4653} |
| `processes` | {'int': 4653} |
| `pssFallbackProcesses` | {'int': 4653} |
| `pssShmemKb` | {'int': 4653} |
| `shmemKb` | {'int': 4653} |
| `systemdProcesses` | {'int': 4653} |
| `systemdPssKb` | {'int': 4653} |
| `tmpfsDevShmKb` | {'int': 4653} |
| `tmpfsOtherKb` | {'int': 4653} |
| `tmpfsRunKb` | {'int': 4653} |
| `tmpfsRunUserKb` | {'int': 4653} |
| `tmpfsTailnetKb` | {'int': 4653} |
| `tmpfsTotalUsedKb` | {'int': 4653} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4653} |
| `boundedLogPssKb` | {'int': 4653} |
| `boxNodeOtherPssKb` | {'int': 4653} |
| `boxSystemPssKb` | {'int': 4653} |
| `cookiePersistPssKb` | {'int': 4653} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4653} |
| `desktopOtherPssKb` | {'int': 4653} |
| `egressTunnelPssKb` | {'int': 4653} |
| `execDaemonPrimaryPssKb` | {'int': 4653} |
| `execDaemonWindowProcesses` | {'int': 4653} |
| `execDaemonWindowPssKb` | {'int': 4653} |
| `exitWatchPssKb` | {'int': 4653} |
| `kind` | {'str': 4653} |
| `memoryTuning` | {'bool': 4653} |
| `memoryWatchPssKb` | {'int': 4653} |
| `picomPssKb` | {'int': 4653} |
| `playwrightServerPssKb` | {'int': 4653} |
| `playwrightWorkerPssKb` | {'int': 4653} |
| `sandHostPssKb` | {'int': 4653} |
| `sessionSyncPssKb` | {'int': 4653} |
| `storeFusePssKb` | {'int': 4653} |
| `supervisorPssKb` | {'int': 4653} |
| `systemdJournaldPssKb` | {'int': 4653} |
| `systemdOtherPssKb` | {'int': 4653} |
| `trustAnchorsPssKb` | {'int': 4653} |
| `uaGovernorPssKb` | {'int': 4653} |
| `unrecognizedNodeProcesses` | {'int': 4653} |
| `unrecognizedNodePssKb` | {'int': 4653} |
| `unrecognizedOtherPssKb` | {'int': 4653} |
| `webBotAuthPssKb` | {'int': 4653} |
| `websockifyPssKb` | {'int': 4653} |
| `windowRouterPssKb` | {'int': 4653} |
| `x11vncPssKb` | {'int': 4653} |
| `xfcePanelPssKb` | {'int': 4653} |
| `xfwm4PssKb` | {'int': 4653} |
| `xvfbPssKb` | {'int': 4653} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 988} |
| `kind` | {'str': 988} |
| `source` | {'str': 988} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4653 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
