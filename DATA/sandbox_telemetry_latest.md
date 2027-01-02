# sandbox_telemetry_parse — 2027-01-02 13:45:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7816800 lines=11169
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5042 |
| `process_role_sample` | 5042 |
| `store_fuse_start` | 1073 |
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
| `chromeBrowserPssKb` | {'int': 5042} |
| `chromeGpuPssKb` | {'int': 5042} |
| `chromeOtherPssKb` | {'int': 5042} |
| `chromeProcesses` | {'int': 5042} |
| `chromeProfiles` | {'int': 5042} |
| `chromeRendererMaxPssKb` | {'int': 5042} |
| `chromeRendererPssKb` | {'int': 5042} |
| `chromeRenderers` | {'int': 5042} |
| `chromeTabs` | {'int': 5042} |
| `chromeTabsProbedProfiles` | {'int': 5042} |
| `chromeUtilityPssKb` | {'int': 5042} |
| `desktopPssKb` | {'int': 5042} |
| `hostPssKb` | {'int': 5042} |
| `initMode` | {'str': 5042} |
| `kind` | {'str': 5042} |
| `memAvailableKb` | {'int': 5042} |
| `memTotalKb` | {'int': 5042} |
| `memoryTuning` | {'bool': 5042} |
| `otherPssKb` | {'int': 5042} |
| `processes` | {'int': 5042} |
| `pssFallbackProcesses` | {'int': 5042} |
| `pssShmemKb` | {'int': 5042} |
| `shmemKb` | {'int': 5042} |
| `systemdProcesses` | {'int': 5042} |
| `systemdPssKb` | {'int': 5042} |
| `tmpfsDevShmKb` | {'int': 5042} |
| `tmpfsOtherKb` | {'int': 5042} |
| `tmpfsRunKb` | {'int': 5042} |
| `tmpfsRunUserKb` | {'int': 5042} |
| `tmpfsTailnetKb` | {'int': 5042} |
| `tmpfsTotalUsedKb` | {'int': 5042} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5042} |
| `boundedLogPssKb` | {'int': 5042} |
| `boxNodeOtherPssKb` | {'int': 5042} |
| `boxSystemPssKb` | {'int': 5042} |
| `cookiePersistPssKb` | {'int': 5042} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5042} |
| `desktopOtherPssKb` | {'int': 5042} |
| `egressTunnelPssKb` | {'int': 5042} |
| `execDaemonPrimaryPssKb` | {'int': 5042} |
| `execDaemonWindowProcesses` | {'int': 5042} |
| `execDaemonWindowPssKb` | {'int': 5042} |
| `exitWatchPssKb` | {'int': 5042} |
| `kind` | {'str': 5042} |
| `memoryTuning` | {'bool': 5042} |
| `memoryWatchPssKb` | {'int': 5042} |
| `picomPssKb` | {'int': 5042} |
| `playwrightServerPssKb` | {'int': 5042} |
| `playwrightWorkerPssKb` | {'int': 5042} |
| `sandHostPssKb` | {'int': 5042} |
| `sessionSyncPssKb` | {'int': 5042} |
| `storeFusePssKb` | {'int': 5042} |
| `supervisorPssKb` | {'int': 5042} |
| `systemdJournaldPssKb` | {'int': 5042} |
| `systemdOtherPssKb` | {'int': 5042} |
| `trustAnchorsPssKb` | {'int': 5042} |
| `uaGovernorPssKb` | {'int': 5042} |
| `unrecognizedNodeProcesses` | {'int': 5042} |
| `unrecognizedNodePssKb` | {'int': 5042} |
| `unrecognizedOtherPssKb` | {'int': 5042} |
| `webBotAuthPssKb` | {'int': 5042} |
| `websockifyPssKb` | {'int': 5042} |
| `windowRouterPssKb` | {'int': 5042} |
| `x11vncPssKb` | {'int': 5042} |
| `xfcePanelPssKb` | {'int': 5042} |
| `xfwm4PssKb` | {'int': 5042} |
| `xvfbPssKb` | {'int': 5042} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1073} |
| `kind` | {'str': 1073} |
| `source` | {'str': 1073} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5042 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
