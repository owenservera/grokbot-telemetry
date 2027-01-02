# sandbox_telemetry_parse — 2027-01-02 09:05:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7511101 lines=10730
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4845 |
| `process_role_sample` | 4845 |
| `store_fuse_start` | 1028 |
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
| `chromeBrowserPssKb` | {'int': 4845} |
| `chromeGpuPssKb` | {'int': 4845} |
| `chromeOtherPssKb` | {'int': 4845} |
| `chromeProcesses` | {'int': 4845} |
| `chromeProfiles` | {'int': 4845} |
| `chromeRendererMaxPssKb` | {'int': 4845} |
| `chromeRendererPssKb` | {'int': 4845} |
| `chromeRenderers` | {'int': 4845} |
| `chromeTabs` | {'int': 4845} |
| `chromeTabsProbedProfiles` | {'int': 4845} |
| `chromeUtilityPssKb` | {'int': 4845} |
| `desktopPssKb` | {'int': 4845} |
| `hostPssKb` | {'int': 4845} |
| `initMode` | {'str': 4845} |
| `kind` | {'str': 4845} |
| `memAvailableKb` | {'int': 4845} |
| `memTotalKb` | {'int': 4845} |
| `memoryTuning` | {'bool': 4845} |
| `otherPssKb` | {'int': 4845} |
| `processes` | {'int': 4845} |
| `pssFallbackProcesses` | {'int': 4845} |
| `pssShmemKb` | {'int': 4845} |
| `shmemKb` | {'int': 4845} |
| `systemdProcesses` | {'int': 4845} |
| `systemdPssKb` | {'int': 4845} |
| `tmpfsDevShmKb` | {'int': 4845} |
| `tmpfsOtherKb` | {'int': 4845} |
| `tmpfsRunKb` | {'int': 4845} |
| `tmpfsRunUserKb` | {'int': 4845} |
| `tmpfsTailnetKb` | {'int': 4845} |
| `tmpfsTotalUsedKb` | {'int': 4845} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4845} |
| `boundedLogPssKb` | {'int': 4845} |
| `boxNodeOtherPssKb` | {'int': 4845} |
| `boxSystemPssKb` | {'int': 4845} |
| `cookiePersistPssKb` | {'int': 4845} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4845} |
| `desktopOtherPssKb` | {'int': 4845} |
| `egressTunnelPssKb` | {'int': 4845} |
| `execDaemonPrimaryPssKb` | {'int': 4845} |
| `execDaemonWindowProcesses` | {'int': 4845} |
| `execDaemonWindowPssKb` | {'int': 4845} |
| `exitWatchPssKb` | {'int': 4845} |
| `kind` | {'str': 4845} |
| `memoryTuning` | {'bool': 4845} |
| `memoryWatchPssKb` | {'int': 4845} |
| `picomPssKb` | {'int': 4845} |
| `playwrightServerPssKb` | {'int': 4845} |
| `playwrightWorkerPssKb` | {'int': 4845} |
| `sandHostPssKb` | {'int': 4845} |
| `sessionSyncPssKb` | {'int': 4845} |
| `storeFusePssKb` | {'int': 4845} |
| `supervisorPssKb` | {'int': 4845} |
| `systemdJournaldPssKb` | {'int': 4845} |
| `systemdOtherPssKb` | {'int': 4845} |
| `trustAnchorsPssKb` | {'int': 4845} |
| `uaGovernorPssKb` | {'int': 4845} |
| `unrecognizedNodeProcesses` | {'int': 4845} |
| `unrecognizedNodePssKb` | {'int': 4845} |
| `unrecognizedOtherPssKb` | {'int': 4845} |
| `webBotAuthPssKb` | {'int': 4845} |
| `websockifyPssKb` | {'int': 4845} |
| `windowRouterPssKb` | {'int': 4845} |
| `x11vncPssKb` | {'int': 4845} |
| `xfcePanelPssKb` | {'int': 4845} |
| `xfwm4PssKb` | {'int': 4845} |
| `xvfbPssKb` | {'int': 4845} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1028} |
| `kind` | {'str': 1028} |
| `source` | {'str': 1028} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4845 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
