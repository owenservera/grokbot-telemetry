# sandbox_telemetry_parse — 2027-01-02 11:06:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7652088 lines=10930
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4936 |
| `process_role_sample` | 4936 |
| `store_fuse_start` | 1046 |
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
| `chromeBrowserPssKb` | {'int': 4936} |
| `chromeGpuPssKb` | {'int': 4936} |
| `chromeOtherPssKb` | {'int': 4936} |
| `chromeProcesses` | {'int': 4936} |
| `chromeProfiles` | {'int': 4936} |
| `chromeRendererMaxPssKb` | {'int': 4936} |
| `chromeRendererPssKb` | {'int': 4936} |
| `chromeRenderers` | {'int': 4936} |
| `chromeTabs` | {'int': 4936} |
| `chromeTabsProbedProfiles` | {'int': 4936} |
| `chromeUtilityPssKb` | {'int': 4936} |
| `desktopPssKb` | {'int': 4936} |
| `hostPssKb` | {'int': 4936} |
| `initMode` | {'str': 4936} |
| `kind` | {'str': 4936} |
| `memAvailableKb` | {'int': 4936} |
| `memTotalKb` | {'int': 4936} |
| `memoryTuning` | {'bool': 4936} |
| `otherPssKb` | {'int': 4936} |
| `processes` | {'int': 4936} |
| `pssFallbackProcesses` | {'int': 4936} |
| `pssShmemKb` | {'int': 4936} |
| `shmemKb` | {'int': 4936} |
| `systemdProcesses` | {'int': 4936} |
| `systemdPssKb` | {'int': 4936} |
| `tmpfsDevShmKb` | {'int': 4936} |
| `tmpfsOtherKb` | {'int': 4936} |
| `tmpfsRunKb` | {'int': 4936} |
| `tmpfsRunUserKb` | {'int': 4936} |
| `tmpfsTailnetKb` | {'int': 4936} |
| `tmpfsTotalUsedKb` | {'int': 4936} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4936} |
| `boundedLogPssKb` | {'int': 4936} |
| `boxNodeOtherPssKb` | {'int': 4936} |
| `boxSystemPssKb` | {'int': 4936} |
| `cookiePersistPssKb` | {'int': 4936} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4936} |
| `desktopOtherPssKb` | {'int': 4936} |
| `egressTunnelPssKb` | {'int': 4936} |
| `execDaemonPrimaryPssKb` | {'int': 4936} |
| `execDaemonWindowProcesses` | {'int': 4936} |
| `execDaemonWindowPssKb` | {'int': 4936} |
| `exitWatchPssKb` | {'int': 4936} |
| `kind` | {'str': 4936} |
| `memoryTuning` | {'bool': 4936} |
| `memoryWatchPssKb` | {'int': 4936} |
| `picomPssKb` | {'int': 4936} |
| `playwrightServerPssKb` | {'int': 4936} |
| `playwrightWorkerPssKb` | {'int': 4936} |
| `sandHostPssKb` | {'int': 4936} |
| `sessionSyncPssKb` | {'int': 4936} |
| `storeFusePssKb` | {'int': 4936} |
| `supervisorPssKb` | {'int': 4936} |
| `systemdJournaldPssKb` | {'int': 4936} |
| `systemdOtherPssKb` | {'int': 4936} |
| `trustAnchorsPssKb` | {'int': 4936} |
| `uaGovernorPssKb` | {'int': 4936} |
| `unrecognizedNodeProcesses` | {'int': 4936} |
| `unrecognizedNodePssKb` | {'int': 4936} |
| `unrecognizedOtherPssKb` | {'int': 4936} |
| `webBotAuthPssKb` | {'int': 4936} |
| `websockifyPssKb` | {'int': 4936} |
| `windowRouterPssKb` | {'int': 4936} |
| `x11vncPssKb` | {'int': 4936} |
| `xfcePanelPssKb` | {'int': 4936} |
| `xfwm4PssKb` | {'int': 4936} |
| `xvfbPssKb` | {'int': 4936} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1046} |
| `kind` | {'str': 1046} |
| `source` | {'str': 1046} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4936 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
