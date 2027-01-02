# sandbox_telemetry_parse — 2027-01-02 01:53:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7041480 lines=10061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4542 |
| `process_role_sample` | 4542 |
| `store_fuse_start` | 965 |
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
| `chromeBrowserPssKb` | {'int': 4542} |
| `chromeGpuPssKb` | {'int': 4542} |
| `chromeOtherPssKb` | {'int': 4542} |
| `chromeProcesses` | {'int': 4542} |
| `chromeProfiles` | {'int': 4542} |
| `chromeRendererMaxPssKb` | {'int': 4542} |
| `chromeRendererPssKb` | {'int': 4542} |
| `chromeRenderers` | {'int': 4542} |
| `chromeTabs` | {'int': 4542} |
| `chromeTabsProbedProfiles` | {'int': 4542} |
| `chromeUtilityPssKb` | {'int': 4542} |
| `desktopPssKb` | {'int': 4542} |
| `hostPssKb` | {'int': 4542} |
| `initMode` | {'str': 4542} |
| `kind` | {'str': 4542} |
| `memAvailableKb` | {'int': 4542} |
| `memTotalKb` | {'int': 4542} |
| `memoryTuning` | {'bool': 4542} |
| `otherPssKb` | {'int': 4542} |
| `processes` | {'int': 4542} |
| `pssFallbackProcesses` | {'int': 4542} |
| `pssShmemKb` | {'int': 4542} |
| `shmemKb` | {'int': 4542} |
| `systemdProcesses` | {'int': 4542} |
| `systemdPssKb` | {'int': 4542} |
| `tmpfsDevShmKb` | {'int': 4542} |
| `tmpfsOtherKb` | {'int': 4542} |
| `tmpfsRunKb` | {'int': 4542} |
| `tmpfsRunUserKb` | {'int': 4542} |
| `tmpfsTailnetKb` | {'int': 4542} |
| `tmpfsTotalUsedKb` | {'int': 4542} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4542} |
| `boundedLogPssKb` | {'int': 4542} |
| `boxNodeOtherPssKb` | {'int': 4542} |
| `boxSystemPssKb` | {'int': 4542} |
| `cookiePersistPssKb` | {'int': 4542} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4542} |
| `desktopOtherPssKb` | {'int': 4542} |
| `egressTunnelPssKb` | {'int': 4542} |
| `execDaemonPrimaryPssKb` | {'int': 4542} |
| `execDaemonWindowProcesses` | {'int': 4542} |
| `execDaemonWindowPssKb` | {'int': 4542} |
| `exitWatchPssKb` | {'int': 4542} |
| `kind` | {'str': 4542} |
| `memoryTuning` | {'bool': 4542} |
| `memoryWatchPssKb` | {'int': 4542} |
| `picomPssKb` | {'int': 4542} |
| `playwrightServerPssKb` | {'int': 4542} |
| `playwrightWorkerPssKb` | {'int': 4542} |
| `sandHostPssKb` | {'int': 4542} |
| `sessionSyncPssKb` | {'int': 4542} |
| `storeFusePssKb` | {'int': 4542} |
| `supervisorPssKb` | {'int': 4542} |
| `systemdJournaldPssKb` | {'int': 4542} |
| `systemdOtherPssKb` | {'int': 4542} |
| `trustAnchorsPssKb` | {'int': 4542} |
| `uaGovernorPssKb` | {'int': 4542} |
| `unrecognizedNodeProcesses` | {'int': 4542} |
| `unrecognizedNodePssKb` | {'int': 4542} |
| `unrecognizedOtherPssKb` | {'int': 4542} |
| `webBotAuthPssKb` | {'int': 4542} |
| `websockifyPssKb` | {'int': 4542} |
| `windowRouterPssKb` | {'int': 4542} |
| `x11vncPssKb` | {'int': 4542} |
| `xfcePanelPssKb` | {'int': 4542} |
| `xfwm4PssKb` | {'int': 4542} |
| `xvfbPssKb` | {'int': 4542} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4542 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
