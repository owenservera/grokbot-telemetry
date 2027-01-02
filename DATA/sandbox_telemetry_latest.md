# sandbox_telemetry_parse — 2027-01-02 06:20:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7332937 lines=10477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4730 |
| `process_role_sample` | 4730 |
| `store_fuse_start` | 1005 |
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
| `chromeBrowserPssKb` | {'int': 4730} |
| `chromeGpuPssKb` | {'int': 4730} |
| `chromeOtherPssKb` | {'int': 4730} |
| `chromeProcesses` | {'int': 4730} |
| `chromeProfiles` | {'int': 4730} |
| `chromeRendererMaxPssKb` | {'int': 4730} |
| `chromeRendererPssKb` | {'int': 4730} |
| `chromeRenderers` | {'int': 4730} |
| `chromeTabs` | {'int': 4730} |
| `chromeTabsProbedProfiles` | {'int': 4730} |
| `chromeUtilityPssKb` | {'int': 4730} |
| `desktopPssKb` | {'int': 4730} |
| `hostPssKb` | {'int': 4730} |
| `initMode` | {'str': 4730} |
| `kind` | {'str': 4730} |
| `memAvailableKb` | {'int': 4730} |
| `memTotalKb` | {'int': 4730} |
| `memoryTuning` | {'bool': 4730} |
| `otherPssKb` | {'int': 4730} |
| `processes` | {'int': 4730} |
| `pssFallbackProcesses` | {'int': 4730} |
| `pssShmemKb` | {'int': 4730} |
| `shmemKb` | {'int': 4730} |
| `systemdProcesses` | {'int': 4730} |
| `systemdPssKb` | {'int': 4730} |
| `tmpfsDevShmKb` | {'int': 4730} |
| `tmpfsOtherKb` | {'int': 4730} |
| `tmpfsRunKb` | {'int': 4730} |
| `tmpfsRunUserKb` | {'int': 4730} |
| `tmpfsTailnetKb` | {'int': 4730} |
| `tmpfsTotalUsedKb` | {'int': 4730} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4730} |
| `boundedLogPssKb` | {'int': 4730} |
| `boxNodeOtherPssKb` | {'int': 4730} |
| `boxSystemPssKb` | {'int': 4730} |
| `cookiePersistPssKb` | {'int': 4730} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4730} |
| `desktopOtherPssKb` | {'int': 4730} |
| `egressTunnelPssKb` | {'int': 4730} |
| `execDaemonPrimaryPssKb` | {'int': 4730} |
| `execDaemonWindowProcesses` | {'int': 4730} |
| `execDaemonWindowPssKb` | {'int': 4730} |
| `exitWatchPssKb` | {'int': 4730} |
| `kind` | {'str': 4730} |
| `memoryTuning` | {'bool': 4730} |
| `memoryWatchPssKb` | {'int': 4730} |
| `picomPssKb` | {'int': 4730} |
| `playwrightServerPssKb` | {'int': 4730} |
| `playwrightWorkerPssKb` | {'int': 4730} |
| `sandHostPssKb` | {'int': 4730} |
| `sessionSyncPssKb` | {'int': 4730} |
| `storeFusePssKb` | {'int': 4730} |
| `supervisorPssKb` | {'int': 4730} |
| `systemdJournaldPssKb` | {'int': 4730} |
| `systemdOtherPssKb` | {'int': 4730} |
| `trustAnchorsPssKb` | {'int': 4730} |
| `uaGovernorPssKb` | {'int': 4730} |
| `unrecognizedNodeProcesses` | {'int': 4730} |
| `unrecognizedNodePssKb` | {'int': 4730} |
| `unrecognizedOtherPssKb` | {'int': 4730} |
| `webBotAuthPssKb` | {'int': 4730} |
| `websockifyPssKb` | {'int': 4730} |
| `windowRouterPssKb` | {'int': 4730} |
| `x11vncPssKb` | {'int': 4730} |
| `xfcePanelPssKb` | {'int': 4730} |
| `xfwm4PssKb` | {'int': 4730} |
| `xvfbPssKb` | {'int': 4730} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1005} |
| `kind` | {'str': 1005} |
| `source` | {'str': 1005} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4730 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
