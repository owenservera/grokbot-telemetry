# sandbox_telemetry_parse — 2027-01-02 14:11:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7840186 lines=11204
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5057 |
| `process_role_sample` | 5057 |
| `store_fuse_start` | 1078 |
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
| `chromeBrowserPssKb` | {'int': 5057} |
| `chromeGpuPssKb` | {'int': 5057} |
| `chromeOtherPssKb` | {'int': 5057} |
| `chromeProcesses` | {'int': 5057} |
| `chromeProfiles` | {'int': 5057} |
| `chromeRendererMaxPssKb` | {'int': 5057} |
| `chromeRendererPssKb` | {'int': 5057} |
| `chromeRenderers` | {'int': 5057} |
| `chromeTabs` | {'int': 5057} |
| `chromeTabsProbedProfiles` | {'int': 5057} |
| `chromeUtilityPssKb` | {'int': 5057} |
| `desktopPssKb` | {'int': 5057} |
| `hostPssKb` | {'int': 5057} |
| `initMode` | {'str': 5057} |
| `kind` | {'str': 5057} |
| `memAvailableKb` | {'int': 5057} |
| `memTotalKb` | {'int': 5057} |
| `memoryTuning` | {'bool': 5057} |
| `otherPssKb` | {'int': 5057} |
| `processes` | {'int': 5057} |
| `pssFallbackProcesses` | {'int': 5057} |
| `pssShmemKb` | {'int': 5057} |
| `shmemKb` | {'int': 5057} |
| `systemdProcesses` | {'int': 5057} |
| `systemdPssKb` | {'int': 5057} |
| `tmpfsDevShmKb` | {'int': 5057} |
| `tmpfsOtherKb` | {'int': 5057} |
| `tmpfsRunKb` | {'int': 5057} |
| `tmpfsRunUserKb` | {'int': 5057} |
| `tmpfsTailnetKb` | {'int': 5057} |
| `tmpfsTotalUsedKb` | {'int': 5057} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5057} |
| `boundedLogPssKb` | {'int': 5057} |
| `boxNodeOtherPssKb` | {'int': 5057} |
| `boxSystemPssKb` | {'int': 5057} |
| `cookiePersistPssKb` | {'int': 5057} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5057} |
| `desktopOtherPssKb` | {'int': 5057} |
| `egressTunnelPssKb` | {'int': 5057} |
| `execDaemonPrimaryPssKb` | {'int': 5057} |
| `execDaemonWindowProcesses` | {'int': 5057} |
| `execDaemonWindowPssKb` | {'int': 5057} |
| `exitWatchPssKb` | {'int': 5057} |
| `kind` | {'str': 5057} |
| `memoryTuning` | {'bool': 5057} |
| `memoryWatchPssKb` | {'int': 5057} |
| `picomPssKb` | {'int': 5057} |
| `playwrightServerPssKb` | {'int': 5057} |
| `playwrightWorkerPssKb` | {'int': 5057} |
| `sandHostPssKb` | {'int': 5057} |
| `sessionSyncPssKb` | {'int': 5057} |
| `storeFusePssKb` | {'int': 5057} |
| `supervisorPssKb` | {'int': 5057} |
| `systemdJournaldPssKb` | {'int': 5057} |
| `systemdOtherPssKb` | {'int': 5057} |
| `trustAnchorsPssKb` | {'int': 5057} |
| `uaGovernorPssKb` | {'int': 5057} |
| `unrecognizedNodeProcesses` | {'int': 5057} |
| `unrecognizedNodePssKb` | {'int': 5057} |
| `unrecognizedOtherPssKb` | {'int': 5057} |
| `webBotAuthPssKb` | {'int': 5057} |
| `websockifyPssKb` | {'int': 5057} |
| `windowRouterPssKb` | {'int': 5057} |
| `x11vncPssKb` | {'int': 5057} |
| `xfcePanelPssKb` | {'int': 5057} |
| `xfwm4PssKb` | {'int': 5057} |
| `xvfbPssKb` | {'int': 5057} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1078} |
| `kind` | {'str': 1078} |
| `source` | {'str': 1078} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5057 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
