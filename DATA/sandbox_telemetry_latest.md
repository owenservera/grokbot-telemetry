# sandbox_telemetry_parse — 2027-01-02 07:19:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7399615 lines=10572
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4773 |
| `process_role_sample` | 4773 |
| `store_fuse_start` | 1014 |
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
| `chromeBrowserPssKb` | {'int': 4773} |
| `chromeGpuPssKb` | {'int': 4773} |
| `chromeOtherPssKb` | {'int': 4773} |
| `chromeProcesses` | {'int': 4773} |
| `chromeProfiles` | {'int': 4773} |
| `chromeRendererMaxPssKb` | {'int': 4773} |
| `chromeRendererPssKb` | {'int': 4773} |
| `chromeRenderers` | {'int': 4773} |
| `chromeTabs` | {'int': 4773} |
| `chromeTabsProbedProfiles` | {'int': 4773} |
| `chromeUtilityPssKb` | {'int': 4773} |
| `desktopPssKb` | {'int': 4773} |
| `hostPssKb` | {'int': 4773} |
| `initMode` | {'str': 4773} |
| `kind` | {'str': 4773} |
| `memAvailableKb` | {'int': 4773} |
| `memTotalKb` | {'int': 4773} |
| `memoryTuning` | {'bool': 4773} |
| `otherPssKb` | {'int': 4773} |
| `processes` | {'int': 4773} |
| `pssFallbackProcesses` | {'int': 4773} |
| `pssShmemKb` | {'int': 4773} |
| `shmemKb` | {'int': 4773} |
| `systemdProcesses` | {'int': 4773} |
| `systemdPssKb` | {'int': 4773} |
| `tmpfsDevShmKb` | {'int': 4773} |
| `tmpfsOtherKb` | {'int': 4773} |
| `tmpfsRunKb` | {'int': 4773} |
| `tmpfsRunUserKb` | {'int': 4773} |
| `tmpfsTailnetKb` | {'int': 4773} |
| `tmpfsTotalUsedKb` | {'int': 4773} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4773} |
| `boundedLogPssKb` | {'int': 4773} |
| `boxNodeOtherPssKb` | {'int': 4773} |
| `boxSystemPssKb` | {'int': 4773} |
| `cookiePersistPssKb` | {'int': 4773} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4773} |
| `desktopOtherPssKb` | {'int': 4773} |
| `egressTunnelPssKb` | {'int': 4773} |
| `execDaemonPrimaryPssKb` | {'int': 4773} |
| `execDaemonWindowProcesses` | {'int': 4773} |
| `execDaemonWindowPssKb` | {'int': 4773} |
| `exitWatchPssKb` | {'int': 4773} |
| `kind` | {'str': 4773} |
| `memoryTuning` | {'bool': 4773} |
| `memoryWatchPssKb` | {'int': 4773} |
| `picomPssKb` | {'int': 4773} |
| `playwrightServerPssKb` | {'int': 4773} |
| `playwrightWorkerPssKb` | {'int': 4773} |
| `sandHostPssKb` | {'int': 4773} |
| `sessionSyncPssKb` | {'int': 4773} |
| `storeFusePssKb` | {'int': 4773} |
| `supervisorPssKb` | {'int': 4773} |
| `systemdJournaldPssKb` | {'int': 4773} |
| `systemdOtherPssKb` | {'int': 4773} |
| `trustAnchorsPssKb` | {'int': 4773} |
| `uaGovernorPssKb` | {'int': 4773} |
| `unrecognizedNodeProcesses` | {'int': 4773} |
| `unrecognizedNodePssKb` | {'int': 4773} |
| `unrecognizedOtherPssKb` | {'int': 4773} |
| `webBotAuthPssKb` | {'int': 4773} |
| `websockifyPssKb` | {'int': 4773} |
| `windowRouterPssKb` | {'int': 4773} |
| `x11vncPssKb` | {'int': 4773} |
| `xfcePanelPssKb` | {'int': 4773} |
| `xfwm4PssKb` | {'int': 4773} |
| `xvfbPssKb` | {'int': 4773} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1014} |
| `kind` | {'str': 1014} |
| `source` | {'str': 1014} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4773 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
