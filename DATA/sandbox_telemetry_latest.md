# sandbox_telemetry_parse — 2027-01-02 17:18:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8059816 lines=11510
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5199 |
| `process_role_sample` | 5199 |
| `store_fuse_start` | 1098 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 5199} |
| `chromeGpuPssKb` | {'int': 5199} |
| `chromeOtherPssKb` | {'int': 5199} |
| `chromeProcesses` | {'int': 5199} |
| `chromeProfiles` | {'int': 5199} |
| `chromeRendererMaxPssKb` | {'int': 5199} |
| `chromeRendererPssKb` | {'int': 5199} |
| `chromeRenderers` | {'int': 5199} |
| `chromeTabs` | {'int': 5199} |
| `chromeTabsProbedProfiles` | {'int': 5199} |
| `chromeUtilityPssKb` | {'int': 5199} |
| `desktopPssKb` | {'int': 5199} |
| `hostPssKb` | {'int': 5199} |
| `initMode` | {'str': 5199} |
| `kind` | {'str': 5199} |
| `memAvailableKb` | {'int': 5199} |
| `memTotalKb` | {'int': 5199} |
| `memoryTuning` | {'bool': 5199} |
| `otherPssKb` | {'int': 5199} |
| `processes` | {'int': 5199} |
| `pssFallbackProcesses` | {'int': 5199} |
| `pssShmemKb` | {'int': 5199} |
| `shmemKb` | {'int': 5199} |
| `systemdProcesses` | {'int': 5199} |
| `systemdPssKb` | {'int': 5199} |
| `tmpfsDevShmKb` | {'int': 5199} |
| `tmpfsOtherKb` | {'int': 5199} |
| `tmpfsRunKb` | {'int': 5199} |
| `tmpfsRunUserKb` | {'int': 5199} |
| `tmpfsTailnetKb` | {'int': 5199} |
| `tmpfsTotalUsedKb` | {'int': 5199} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5199} |
| `boundedLogPssKb` | {'int': 5199} |
| `boxNodeOtherPssKb` | {'int': 5199} |
| `boxSystemPssKb` | {'int': 5199} |
| `cookiePersistPssKb` | {'int': 5199} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5199} |
| `desktopOtherPssKb` | {'int': 5199} |
| `egressTunnelPssKb` | {'int': 5199} |
| `execDaemonPrimaryPssKb` | {'int': 5199} |
| `execDaemonWindowProcesses` | {'int': 5199} |
| `execDaemonWindowPssKb` | {'int': 5199} |
| `exitWatchPssKb` | {'int': 5199} |
| `kind` | {'str': 5199} |
| `memoryTuning` | {'bool': 5199} |
| `memoryWatchPssKb` | {'int': 5199} |
| `picomPssKb` | {'int': 5199} |
| `playwrightServerPssKb` | {'int': 5199} |
| `playwrightWorkerPssKb` | {'int': 5199} |
| `sandHostPssKb` | {'int': 5199} |
| `sessionSyncPssKb` | {'int': 5199} |
| `storeFusePssKb` | {'int': 5199} |
| `supervisorPssKb` | {'int': 5199} |
| `systemdJournaldPssKb` | {'int': 5199} |
| `systemdOtherPssKb` | {'int': 5199} |
| `trustAnchorsPssKb` | {'int': 5199} |
| `uaGovernorPssKb` | {'int': 5199} |
| `unrecognizedNodeProcesses` | {'int': 5199} |
| `unrecognizedNodePssKb` | {'int': 5199} |
| `unrecognizedOtherPssKb` | {'int': 5199} |
| `webBotAuthPssKb` | {'int': 5199} |
| `websockifyPssKb` | {'int': 5199} |
| `windowRouterPssKb` | {'int': 5199} |
| `x11vncPssKb` | {'int': 5199} |
| `xfcePanelPssKb` | {'int': 5199} |
| `xfwm4PssKb` | {'int': 5199} |
| `xvfbPssKb` | {'int': 5199} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1098} |
| `kind` | {'str': 1098} |
| `source` | {'str': 1098} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5199 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
