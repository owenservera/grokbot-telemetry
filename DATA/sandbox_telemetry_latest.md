# sandbox_telemetry_parse — 2027-01-02 06:15:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7325256 lines=10467
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4725 |
| `process_role_sample` | 4725 |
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
| `chromeBrowserPssKb` | {'int': 4725} |
| `chromeGpuPssKb` | {'int': 4725} |
| `chromeOtherPssKb` | {'int': 4725} |
| `chromeProcesses` | {'int': 4725} |
| `chromeProfiles` | {'int': 4725} |
| `chromeRendererMaxPssKb` | {'int': 4725} |
| `chromeRendererPssKb` | {'int': 4725} |
| `chromeRenderers` | {'int': 4725} |
| `chromeTabs` | {'int': 4725} |
| `chromeTabsProbedProfiles` | {'int': 4725} |
| `chromeUtilityPssKb` | {'int': 4725} |
| `desktopPssKb` | {'int': 4725} |
| `hostPssKb` | {'int': 4725} |
| `initMode` | {'str': 4725} |
| `kind` | {'str': 4725} |
| `memAvailableKb` | {'int': 4725} |
| `memTotalKb` | {'int': 4725} |
| `memoryTuning` | {'bool': 4725} |
| `otherPssKb` | {'int': 4725} |
| `processes` | {'int': 4725} |
| `pssFallbackProcesses` | {'int': 4725} |
| `pssShmemKb` | {'int': 4725} |
| `shmemKb` | {'int': 4725} |
| `systemdProcesses` | {'int': 4725} |
| `systemdPssKb` | {'int': 4725} |
| `tmpfsDevShmKb` | {'int': 4725} |
| `tmpfsOtherKb` | {'int': 4725} |
| `tmpfsRunKb` | {'int': 4725} |
| `tmpfsRunUserKb` | {'int': 4725} |
| `tmpfsTailnetKb` | {'int': 4725} |
| `tmpfsTotalUsedKb` | {'int': 4725} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4725} |
| `boundedLogPssKb` | {'int': 4725} |
| `boxNodeOtherPssKb` | {'int': 4725} |
| `boxSystemPssKb` | {'int': 4725} |
| `cookiePersistPssKb` | {'int': 4725} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4725} |
| `desktopOtherPssKb` | {'int': 4725} |
| `egressTunnelPssKb` | {'int': 4725} |
| `execDaemonPrimaryPssKb` | {'int': 4725} |
| `execDaemonWindowProcesses` | {'int': 4725} |
| `execDaemonWindowPssKb` | {'int': 4725} |
| `exitWatchPssKb` | {'int': 4725} |
| `kind` | {'str': 4725} |
| `memoryTuning` | {'bool': 4725} |
| `memoryWatchPssKb` | {'int': 4725} |
| `picomPssKb` | {'int': 4725} |
| `playwrightServerPssKb` | {'int': 4725} |
| `playwrightWorkerPssKb` | {'int': 4725} |
| `sandHostPssKb` | {'int': 4725} |
| `sessionSyncPssKb` | {'int': 4725} |
| `storeFusePssKb` | {'int': 4725} |
| `supervisorPssKb` | {'int': 4725} |
| `systemdJournaldPssKb` | {'int': 4725} |
| `systemdOtherPssKb` | {'int': 4725} |
| `trustAnchorsPssKb` | {'int': 4725} |
| `uaGovernorPssKb` | {'int': 4725} |
| `unrecognizedNodeProcesses` | {'int': 4725} |
| `unrecognizedNodePssKb` | {'int': 4725} |
| `unrecognizedOtherPssKb` | {'int': 4725} |
| `webBotAuthPssKb` | {'int': 4725} |
| `websockifyPssKb` | {'int': 4725} |
| `windowRouterPssKb` | {'int': 4725} |
| `x11vncPssKb` | {'int': 4725} |
| `xfcePanelPssKb` | {'int': 4725} |
| `xfwm4PssKb` | {'int': 4725} |
| `xvfbPssKb` | {'int': 4725} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1005} |
| `kind` | {'str': 1005} |
| `source` | {'str': 1005} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4725 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
