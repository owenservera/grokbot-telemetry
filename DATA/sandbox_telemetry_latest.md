# sandbox_telemetry_parse — 2027-01-02 07:06:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7382652 lines=10549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4762 |
| `process_role_sample` | 4762 |
| `store_fuse_start` | 1013 |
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
| `chromeBrowserPssKb` | {'int': 4762} |
| `chromeGpuPssKb` | {'int': 4762} |
| `chromeOtherPssKb` | {'int': 4762} |
| `chromeProcesses` | {'int': 4762} |
| `chromeProfiles` | {'int': 4762} |
| `chromeRendererMaxPssKb` | {'int': 4762} |
| `chromeRendererPssKb` | {'int': 4762} |
| `chromeRenderers` | {'int': 4762} |
| `chromeTabs` | {'int': 4762} |
| `chromeTabsProbedProfiles` | {'int': 4762} |
| `chromeUtilityPssKb` | {'int': 4762} |
| `desktopPssKb` | {'int': 4762} |
| `hostPssKb` | {'int': 4762} |
| `initMode` | {'str': 4762} |
| `kind` | {'str': 4762} |
| `memAvailableKb` | {'int': 4762} |
| `memTotalKb` | {'int': 4762} |
| `memoryTuning` | {'bool': 4762} |
| `otherPssKb` | {'int': 4762} |
| `processes` | {'int': 4762} |
| `pssFallbackProcesses` | {'int': 4762} |
| `pssShmemKb` | {'int': 4762} |
| `shmemKb` | {'int': 4762} |
| `systemdProcesses` | {'int': 4762} |
| `systemdPssKb` | {'int': 4762} |
| `tmpfsDevShmKb` | {'int': 4762} |
| `tmpfsOtherKb` | {'int': 4762} |
| `tmpfsRunKb` | {'int': 4762} |
| `tmpfsRunUserKb` | {'int': 4762} |
| `tmpfsTailnetKb` | {'int': 4762} |
| `tmpfsTotalUsedKb` | {'int': 4762} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4762} |
| `boundedLogPssKb` | {'int': 4762} |
| `boxNodeOtherPssKb` | {'int': 4762} |
| `boxSystemPssKb` | {'int': 4762} |
| `cookiePersistPssKb` | {'int': 4762} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4762} |
| `desktopOtherPssKb` | {'int': 4762} |
| `egressTunnelPssKb` | {'int': 4762} |
| `execDaemonPrimaryPssKb` | {'int': 4762} |
| `execDaemonWindowProcesses` | {'int': 4762} |
| `execDaemonWindowPssKb` | {'int': 4762} |
| `exitWatchPssKb` | {'int': 4762} |
| `kind` | {'str': 4762} |
| `memoryTuning` | {'bool': 4762} |
| `memoryWatchPssKb` | {'int': 4762} |
| `picomPssKb` | {'int': 4762} |
| `playwrightServerPssKb` | {'int': 4762} |
| `playwrightWorkerPssKb` | {'int': 4762} |
| `sandHostPssKb` | {'int': 4762} |
| `sessionSyncPssKb` | {'int': 4762} |
| `storeFusePssKb` | {'int': 4762} |
| `supervisorPssKb` | {'int': 4762} |
| `systemdJournaldPssKb` | {'int': 4762} |
| `systemdOtherPssKb` | {'int': 4762} |
| `trustAnchorsPssKb` | {'int': 4762} |
| `uaGovernorPssKb` | {'int': 4762} |
| `unrecognizedNodeProcesses` | {'int': 4762} |
| `unrecognizedNodePssKb` | {'int': 4762} |
| `unrecognizedOtherPssKb` | {'int': 4762} |
| `webBotAuthPssKb` | {'int': 4762} |
| `websockifyPssKb` | {'int': 4762} |
| `windowRouterPssKb` | {'int': 4762} |
| `x11vncPssKb` | {'int': 4762} |
| `xfcePanelPssKb` | {'int': 4762} |
| `xfwm4PssKb` | {'int': 4762} |
| `xvfbPssKb` | {'int': 4762} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1013} |
| `kind` | {'str': 1013} |
| `source` | {'str': 1013} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4762 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
