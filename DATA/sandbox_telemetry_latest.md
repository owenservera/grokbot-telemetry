# sandbox_telemetry_parse — 2027-01-02 00:55:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6970313 lines=9961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4496 |
| `process_role_sample` | 4496 |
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
| `chromeBrowserPssKb` | {'int': 4496} |
| `chromeGpuPssKb` | {'int': 4496} |
| `chromeOtherPssKb` | {'int': 4496} |
| `chromeProcesses` | {'int': 4496} |
| `chromeProfiles` | {'int': 4496} |
| `chromeRendererMaxPssKb` | {'int': 4496} |
| `chromeRendererPssKb` | {'int': 4496} |
| `chromeRenderers` | {'int': 4496} |
| `chromeTabs` | {'int': 4496} |
| `chromeTabsProbedProfiles` | {'int': 4496} |
| `chromeUtilityPssKb` | {'int': 4496} |
| `desktopPssKb` | {'int': 4496} |
| `hostPssKb` | {'int': 4496} |
| `initMode` | {'str': 4496} |
| `kind` | {'str': 4496} |
| `memAvailableKb` | {'int': 4496} |
| `memTotalKb` | {'int': 4496} |
| `memoryTuning` | {'bool': 4496} |
| `otherPssKb` | {'int': 4496} |
| `processes` | {'int': 4496} |
| `pssFallbackProcesses` | {'int': 4496} |
| `pssShmemKb` | {'int': 4496} |
| `shmemKb` | {'int': 4496} |
| `systemdProcesses` | {'int': 4496} |
| `systemdPssKb` | {'int': 4496} |
| `tmpfsDevShmKb` | {'int': 4496} |
| `tmpfsOtherKb` | {'int': 4496} |
| `tmpfsRunKb` | {'int': 4496} |
| `tmpfsRunUserKb` | {'int': 4496} |
| `tmpfsTailnetKb` | {'int': 4496} |
| `tmpfsTotalUsedKb` | {'int': 4496} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4496} |
| `boundedLogPssKb` | {'int': 4496} |
| `boxNodeOtherPssKb` | {'int': 4496} |
| `boxSystemPssKb` | {'int': 4496} |
| `cookiePersistPssKb` | {'int': 4496} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4496} |
| `desktopOtherPssKb` | {'int': 4496} |
| `egressTunnelPssKb` | {'int': 4496} |
| `execDaemonPrimaryPssKb` | {'int': 4496} |
| `execDaemonWindowProcesses` | {'int': 4496} |
| `execDaemonWindowPssKb` | {'int': 4496} |
| `exitWatchPssKb` | {'int': 4496} |
| `kind` | {'str': 4496} |
| `memoryTuning` | {'bool': 4496} |
| `memoryWatchPssKb` | {'int': 4496} |
| `picomPssKb` | {'int': 4496} |
| `playwrightServerPssKb` | {'int': 4496} |
| `playwrightWorkerPssKb` | {'int': 4496} |
| `sandHostPssKb` | {'int': 4496} |
| `sessionSyncPssKb` | {'int': 4496} |
| `storeFusePssKb` | {'int': 4496} |
| `supervisorPssKb` | {'int': 4496} |
| `systemdJournaldPssKb` | {'int': 4496} |
| `systemdOtherPssKb` | {'int': 4496} |
| `trustAnchorsPssKb` | {'int': 4496} |
| `uaGovernorPssKb` | {'int': 4496} |
| `unrecognizedNodeProcesses` | {'int': 4496} |
| `unrecognizedNodePssKb` | {'int': 4496} |
| `unrecognizedOtherPssKb` | {'int': 4496} |
| `webBotAuthPssKb` | {'int': 4496} |
| `websockifyPssKb` | {'int': 4496} |
| `windowRouterPssKb` | {'int': 4496} |
| `x11vncPssKb` | {'int': 4496} |
| `xfcePanelPssKb` | {'int': 4496} |
| `xfwm4PssKb` | {'int': 4496} |
| `xvfbPssKb` | {'int': 4496} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 957} |
| `kind` | {'str': 957} |
| `source` | {'str': 957} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4496 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
