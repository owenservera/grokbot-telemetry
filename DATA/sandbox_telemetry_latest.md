# sandbox_telemetry_parse — 2027-01-02 08:03:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7440111 lines=10632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4799 |
| `process_role_sample` | 4799 |
| `store_fuse_start` | 1022 |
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
| `chromeBrowserPssKb` | {'int': 4799} |
| `chromeGpuPssKb` | {'int': 4799} |
| `chromeOtherPssKb` | {'int': 4799} |
| `chromeProcesses` | {'int': 4799} |
| `chromeProfiles` | {'int': 4799} |
| `chromeRendererMaxPssKb` | {'int': 4799} |
| `chromeRendererPssKb` | {'int': 4799} |
| `chromeRenderers` | {'int': 4799} |
| `chromeTabs` | {'int': 4799} |
| `chromeTabsProbedProfiles` | {'int': 4799} |
| `chromeUtilityPssKb` | {'int': 4799} |
| `desktopPssKb` | {'int': 4799} |
| `hostPssKb` | {'int': 4799} |
| `initMode` | {'str': 4799} |
| `kind` | {'str': 4799} |
| `memAvailableKb` | {'int': 4799} |
| `memTotalKb` | {'int': 4799} |
| `memoryTuning` | {'bool': 4799} |
| `otherPssKb` | {'int': 4799} |
| `processes` | {'int': 4799} |
| `pssFallbackProcesses` | {'int': 4799} |
| `pssShmemKb` | {'int': 4799} |
| `shmemKb` | {'int': 4799} |
| `systemdProcesses` | {'int': 4799} |
| `systemdPssKb` | {'int': 4799} |
| `tmpfsDevShmKb` | {'int': 4799} |
| `tmpfsOtherKb` | {'int': 4799} |
| `tmpfsRunKb` | {'int': 4799} |
| `tmpfsRunUserKb` | {'int': 4799} |
| `tmpfsTailnetKb` | {'int': 4799} |
| `tmpfsTotalUsedKb` | {'int': 4799} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4799} |
| `boundedLogPssKb` | {'int': 4799} |
| `boxNodeOtherPssKb` | {'int': 4799} |
| `boxSystemPssKb` | {'int': 4799} |
| `cookiePersistPssKb` | {'int': 4799} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4799} |
| `desktopOtherPssKb` | {'int': 4799} |
| `egressTunnelPssKb` | {'int': 4799} |
| `execDaemonPrimaryPssKb` | {'int': 4799} |
| `execDaemonWindowProcesses` | {'int': 4799} |
| `execDaemonWindowPssKb` | {'int': 4799} |
| `exitWatchPssKb` | {'int': 4799} |
| `kind` | {'str': 4799} |
| `memoryTuning` | {'bool': 4799} |
| `memoryWatchPssKb` | {'int': 4799} |
| `picomPssKb` | {'int': 4799} |
| `playwrightServerPssKb` | {'int': 4799} |
| `playwrightWorkerPssKb` | {'int': 4799} |
| `sandHostPssKb` | {'int': 4799} |
| `sessionSyncPssKb` | {'int': 4799} |
| `storeFusePssKb` | {'int': 4799} |
| `supervisorPssKb` | {'int': 4799} |
| `systemdJournaldPssKb` | {'int': 4799} |
| `systemdOtherPssKb` | {'int': 4799} |
| `trustAnchorsPssKb` | {'int': 4799} |
| `uaGovernorPssKb` | {'int': 4799} |
| `unrecognizedNodeProcesses` | {'int': 4799} |
| `unrecognizedNodePssKb` | {'int': 4799} |
| `unrecognizedOtherPssKb` | {'int': 4799} |
| `webBotAuthPssKb` | {'int': 4799} |
| `websockifyPssKb` | {'int': 4799} |
| `windowRouterPssKb` | {'int': 4799} |
| `x11vncPssKb` | {'int': 4799} |
| `xfcePanelPssKb` | {'int': 4799} |
| `xfwm4PssKb` | {'int': 4799} |
| `xvfbPssKb` | {'int': 4799} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1022} |
| `kind` | {'str': 1022} |
| `source` | {'str': 1022} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4799 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
