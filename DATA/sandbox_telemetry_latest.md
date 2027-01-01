# sandbox_telemetry_parse — 2027-01-02 00:04:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6914612 lines=9883
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4460 |
| `process_role_sample` | 4460 |
| `store_fuse_start` | 951 |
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
| `chromeBrowserPssKb` | {'int': 4460} |
| `chromeGpuPssKb` | {'int': 4460} |
| `chromeOtherPssKb` | {'int': 4460} |
| `chromeProcesses` | {'int': 4460} |
| `chromeProfiles` | {'int': 4460} |
| `chromeRendererMaxPssKb` | {'int': 4460} |
| `chromeRendererPssKb` | {'int': 4460} |
| `chromeRenderers` | {'int': 4460} |
| `chromeTabs` | {'int': 4460} |
| `chromeTabsProbedProfiles` | {'int': 4460} |
| `chromeUtilityPssKb` | {'int': 4460} |
| `desktopPssKb` | {'int': 4460} |
| `hostPssKb` | {'int': 4460} |
| `initMode` | {'str': 4460} |
| `kind` | {'str': 4460} |
| `memAvailableKb` | {'int': 4460} |
| `memTotalKb` | {'int': 4460} |
| `memoryTuning` | {'bool': 4460} |
| `otherPssKb` | {'int': 4460} |
| `processes` | {'int': 4460} |
| `pssFallbackProcesses` | {'int': 4460} |
| `pssShmemKb` | {'int': 4460} |
| `shmemKb` | {'int': 4460} |
| `systemdProcesses` | {'int': 4460} |
| `systemdPssKb` | {'int': 4460} |
| `tmpfsDevShmKb` | {'int': 4460} |
| `tmpfsOtherKb` | {'int': 4460} |
| `tmpfsRunKb` | {'int': 4460} |
| `tmpfsRunUserKb` | {'int': 4460} |
| `tmpfsTailnetKb` | {'int': 4460} |
| `tmpfsTotalUsedKb` | {'int': 4460} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4460} |
| `boundedLogPssKb` | {'int': 4460} |
| `boxNodeOtherPssKb` | {'int': 4460} |
| `boxSystemPssKb` | {'int': 4460} |
| `cookiePersistPssKb` | {'int': 4460} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4460} |
| `desktopOtherPssKb` | {'int': 4460} |
| `egressTunnelPssKb` | {'int': 4460} |
| `execDaemonPrimaryPssKb` | {'int': 4460} |
| `execDaemonWindowProcesses` | {'int': 4460} |
| `execDaemonWindowPssKb` | {'int': 4460} |
| `exitWatchPssKb` | {'int': 4460} |
| `kind` | {'str': 4460} |
| `memoryTuning` | {'bool': 4460} |
| `memoryWatchPssKb` | {'int': 4460} |
| `picomPssKb` | {'int': 4460} |
| `playwrightServerPssKb` | {'int': 4460} |
| `playwrightWorkerPssKb` | {'int': 4460} |
| `sandHostPssKb` | {'int': 4460} |
| `sessionSyncPssKb` | {'int': 4460} |
| `storeFusePssKb` | {'int': 4460} |
| `supervisorPssKb` | {'int': 4460} |
| `systemdJournaldPssKb` | {'int': 4460} |
| `systemdOtherPssKb` | {'int': 4460} |
| `trustAnchorsPssKb` | {'int': 4460} |
| `uaGovernorPssKb` | {'int': 4460} |
| `unrecognizedNodeProcesses` | {'int': 4460} |
| `unrecognizedNodePssKb` | {'int': 4460} |
| `unrecognizedOtherPssKb` | {'int': 4460} |
| `webBotAuthPssKb` | {'int': 4460} |
| `websockifyPssKb` | {'int': 4460} |
| `windowRouterPssKb` | {'int': 4460} |
| `x11vncPssKb` | {'int': 4460} |
| `xfcePanelPssKb` | {'int': 4460} |
| `xfwm4PssKb` | {'int': 4460} |
| `xvfbPssKb` | {'int': 4460} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 951} |
| `kind` | {'str': 951} |
| `source` | {'str': 951} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4460 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
