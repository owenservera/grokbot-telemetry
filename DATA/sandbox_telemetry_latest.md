# sandbox_telemetry_parse — 2027-01-02 07:36:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7415200 lines=10595
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4783 |
| `process_role_sample` | 4783 |
| `store_fuse_start` | 1017 |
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
| `chromeBrowserPssKb` | {'int': 4783} |
| `chromeGpuPssKb` | {'int': 4783} |
| `chromeOtherPssKb` | {'int': 4783} |
| `chromeProcesses` | {'int': 4783} |
| `chromeProfiles` | {'int': 4783} |
| `chromeRendererMaxPssKb` | {'int': 4783} |
| `chromeRendererPssKb` | {'int': 4783} |
| `chromeRenderers` | {'int': 4783} |
| `chromeTabs` | {'int': 4783} |
| `chromeTabsProbedProfiles` | {'int': 4783} |
| `chromeUtilityPssKb` | {'int': 4783} |
| `desktopPssKb` | {'int': 4783} |
| `hostPssKb` | {'int': 4783} |
| `initMode` | {'str': 4783} |
| `kind` | {'str': 4783} |
| `memAvailableKb` | {'int': 4783} |
| `memTotalKb` | {'int': 4783} |
| `memoryTuning` | {'bool': 4783} |
| `otherPssKb` | {'int': 4783} |
| `processes` | {'int': 4783} |
| `pssFallbackProcesses` | {'int': 4783} |
| `pssShmemKb` | {'int': 4783} |
| `shmemKb` | {'int': 4783} |
| `systemdProcesses` | {'int': 4783} |
| `systemdPssKb` | {'int': 4783} |
| `tmpfsDevShmKb` | {'int': 4783} |
| `tmpfsOtherKb` | {'int': 4783} |
| `tmpfsRunKb` | {'int': 4783} |
| `tmpfsRunUserKb` | {'int': 4783} |
| `tmpfsTailnetKb` | {'int': 4783} |
| `tmpfsTotalUsedKb` | {'int': 4783} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4783} |
| `boundedLogPssKb` | {'int': 4783} |
| `boxNodeOtherPssKb` | {'int': 4783} |
| `boxSystemPssKb` | {'int': 4783} |
| `cookiePersistPssKb` | {'int': 4783} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4783} |
| `desktopOtherPssKb` | {'int': 4783} |
| `egressTunnelPssKb` | {'int': 4783} |
| `execDaemonPrimaryPssKb` | {'int': 4783} |
| `execDaemonWindowProcesses` | {'int': 4783} |
| `execDaemonWindowPssKb` | {'int': 4783} |
| `exitWatchPssKb` | {'int': 4783} |
| `kind` | {'str': 4783} |
| `memoryTuning` | {'bool': 4783} |
| `memoryWatchPssKb` | {'int': 4783} |
| `picomPssKb` | {'int': 4783} |
| `playwrightServerPssKb` | {'int': 4783} |
| `playwrightWorkerPssKb` | {'int': 4783} |
| `sandHostPssKb` | {'int': 4783} |
| `sessionSyncPssKb` | {'int': 4783} |
| `storeFusePssKb` | {'int': 4783} |
| `supervisorPssKb` | {'int': 4783} |
| `systemdJournaldPssKb` | {'int': 4783} |
| `systemdOtherPssKb` | {'int': 4783} |
| `trustAnchorsPssKb` | {'int': 4783} |
| `uaGovernorPssKb` | {'int': 4783} |
| `unrecognizedNodeProcesses` | {'int': 4783} |
| `unrecognizedNodePssKb` | {'int': 4783} |
| `unrecognizedOtherPssKb` | {'int': 4783} |
| `webBotAuthPssKb` | {'int': 4783} |
| `websockifyPssKb` | {'int': 4783} |
| `windowRouterPssKb` | {'int': 4783} |
| `x11vncPssKb` | {'int': 4783} |
| `xfcePanelPssKb` | {'int': 4783} |
| `xfwm4PssKb` | {'int': 4783} |
| `xvfbPssKb` | {'int': 4783} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1017} |
| `kind` | {'str': 1017} |
| `source` | {'str': 1017} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4783 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
