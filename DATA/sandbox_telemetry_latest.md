# sandbox_telemetry_parse — 2027-01-02 00:42:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6956426 lines=9942
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4487 |
| `process_role_sample` | 4487 |
| `store_fuse_start` | 956 |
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
| `chromeBrowserPssKb` | {'int': 4487} |
| `chromeGpuPssKb` | {'int': 4487} |
| `chromeOtherPssKb` | {'int': 4487} |
| `chromeProcesses` | {'int': 4487} |
| `chromeProfiles` | {'int': 4487} |
| `chromeRendererMaxPssKb` | {'int': 4487} |
| `chromeRendererPssKb` | {'int': 4487} |
| `chromeRenderers` | {'int': 4487} |
| `chromeTabs` | {'int': 4487} |
| `chromeTabsProbedProfiles` | {'int': 4487} |
| `chromeUtilityPssKb` | {'int': 4487} |
| `desktopPssKb` | {'int': 4487} |
| `hostPssKb` | {'int': 4487} |
| `initMode` | {'str': 4487} |
| `kind` | {'str': 4487} |
| `memAvailableKb` | {'int': 4487} |
| `memTotalKb` | {'int': 4487} |
| `memoryTuning` | {'bool': 4487} |
| `otherPssKb` | {'int': 4487} |
| `processes` | {'int': 4487} |
| `pssFallbackProcesses` | {'int': 4487} |
| `pssShmemKb` | {'int': 4487} |
| `shmemKb` | {'int': 4487} |
| `systemdProcesses` | {'int': 4487} |
| `systemdPssKb` | {'int': 4487} |
| `tmpfsDevShmKb` | {'int': 4487} |
| `tmpfsOtherKb` | {'int': 4487} |
| `tmpfsRunKb` | {'int': 4487} |
| `tmpfsRunUserKb` | {'int': 4487} |
| `tmpfsTailnetKb` | {'int': 4487} |
| `tmpfsTotalUsedKb` | {'int': 4487} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4487} |
| `boundedLogPssKb` | {'int': 4487} |
| `boxNodeOtherPssKb` | {'int': 4487} |
| `boxSystemPssKb` | {'int': 4487} |
| `cookiePersistPssKb` | {'int': 4487} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4487} |
| `desktopOtherPssKb` | {'int': 4487} |
| `egressTunnelPssKb` | {'int': 4487} |
| `execDaemonPrimaryPssKb` | {'int': 4487} |
| `execDaemonWindowProcesses` | {'int': 4487} |
| `execDaemonWindowPssKb` | {'int': 4487} |
| `exitWatchPssKb` | {'int': 4487} |
| `kind` | {'str': 4487} |
| `memoryTuning` | {'bool': 4487} |
| `memoryWatchPssKb` | {'int': 4487} |
| `picomPssKb` | {'int': 4487} |
| `playwrightServerPssKb` | {'int': 4487} |
| `playwrightWorkerPssKb` | {'int': 4487} |
| `sandHostPssKb` | {'int': 4487} |
| `sessionSyncPssKb` | {'int': 4487} |
| `storeFusePssKb` | {'int': 4487} |
| `supervisorPssKb` | {'int': 4487} |
| `systemdJournaldPssKb` | {'int': 4487} |
| `systemdOtherPssKb` | {'int': 4487} |
| `trustAnchorsPssKb` | {'int': 4487} |
| `uaGovernorPssKb` | {'int': 4487} |
| `unrecognizedNodeProcesses` | {'int': 4487} |
| `unrecognizedNodePssKb` | {'int': 4487} |
| `unrecognizedOtherPssKb` | {'int': 4487} |
| `webBotAuthPssKb` | {'int': 4487} |
| `websockifyPssKb` | {'int': 4487} |
| `windowRouterPssKb` | {'int': 4487} |
| `x11vncPssKb` | {'int': 4487} |
| `xfcePanelPssKb` | {'int': 4487} |
| `xfwm4PssKb` | {'int': 4487} |
| `xvfbPssKb` | {'int': 4487} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 956} |
| `kind` | {'str': 956} |
| `source` | {'str': 956} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4487 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
