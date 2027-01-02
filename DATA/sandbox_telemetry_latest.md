# sandbox_telemetry_parse — 2027-01-02 03:06:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7123604 lines=10178
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4595 |
| `process_role_sample` | 4595 |
| `store_fuse_start` | 976 |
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
| `chromeBrowserPssKb` | {'int': 4595} |
| `chromeGpuPssKb` | {'int': 4595} |
| `chromeOtherPssKb` | {'int': 4595} |
| `chromeProcesses` | {'int': 4595} |
| `chromeProfiles` | {'int': 4595} |
| `chromeRendererMaxPssKb` | {'int': 4595} |
| `chromeRendererPssKb` | {'int': 4595} |
| `chromeRenderers` | {'int': 4595} |
| `chromeTabs` | {'int': 4595} |
| `chromeTabsProbedProfiles` | {'int': 4595} |
| `chromeUtilityPssKb` | {'int': 4595} |
| `desktopPssKb` | {'int': 4595} |
| `hostPssKb` | {'int': 4595} |
| `initMode` | {'str': 4595} |
| `kind` | {'str': 4595} |
| `memAvailableKb` | {'int': 4595} |
| `memTotalKb` | {'int': 4595} |
| `memoryTuning` | {'bool': 4595} |
| `otherPssKb` | {'int': 4595} |
| `processes` | {'int': 4595} |
| `pssFallbackProcesses` | {'int': 4595} |
| `pssShmemKb` | {'int': 4595} |
| `shmemKb` | {'int': 4595} |
| `systemdProcesses` | {'int': 4595} |
| `systemdPssKb` | {'int': 4595} |
| `tmpfsDevShmKb` | {'int': 4595} |
| `tmpfsOtherKb` | {'int': 4595} |
| `tmpfsRunKb` | {'int': 4595} |
| `tmpfsRunUserKb` | {'int': 4595} |
| `tmpfsTailnetKb` | {'int': 4595} |
| `tmpfsTotalUsedKb` | {'int': 4595} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4595} |
| `boundedLogPssKb` | {'int': 4595} |
| `boxNodeOtherPssKb` | {'int': 4595} |
| `boxSystemPssKb` | {'int': 4595} |
| `cookiePersistPssKb` | {'int': 4595} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4595} |
| `desktopOtherPssKb` | {'int': 4595} |
| `egressTunnelPssKb` | {'int': 4595} |
| `execDaemonPrimaryPssKb` | {'int': 4595} |
| `execDaemonWindowProcesses` | {'int': 4595} |
| `execDaemonWindowPssKb` | {'int': 4595} |
| `exitWatchPssKb` | {'int': 4595} |
| `kind` | {'str': 4595} |
| `memoryTuning` | {'bool': 4595} |
| `memoryWatchPssKb` | {'int': 4595} |
| `picomPssKb` | {'int': 4595} |
| `playwrightServerPssKb` | {'int': 4595} |
| `playwrightWorkerPssKb` | {'int': 4595} |
| `sandHostPssKb` | {'int': 4595} |
| `sessionSyncPssKb` | {'int': 4595} |
| `storeFusePssKb` | {'int': 4595} |
| `supervisorPssKb` | {'int': 4595} |
| `systemdJournaldPssKb` | {'int': 4595} |
| `systemdOtherPssKb` | {'int': 4595} |
| `trustAnchorsPssKb` | {'int': 4595} |
| `uaGovernorPssKb` | {'int': 4595} |
| `unrecognizedNodeProcesses` | {'int': 4595} |
| `unrecognizedNodePssKb` | {'int': 4595} |
| `unrecognizedOtherPssKb` | {'int': 4595} |
| `webBotAuthPssKb` | {'int': 4595} |
| `websockifyPssKb` | {'int': 4595} |
| `windowRouterPssKb` | {'int': 4595} |
| `x11vncPssKb` | {'int': 4595} |
| `xfcePanelPssKb` | {'int': 4595} |
| `xfwm4PssKb` | {'int': 4595} |
| `xvfbPssKb` | {'int': 4595} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 976} |
| `kind` | {'str': 976} |
| `source` | {'str': 976} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4595 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
