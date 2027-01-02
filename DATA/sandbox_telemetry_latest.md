# sandbox_telemetry_parse — 2027-01-02 12:08:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7714207 lines=11020
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4976 |
| `process_role_sample` | 4976 |
| `store_fuse_start` | 1056 |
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
| `chromeBrowserPssKb` | {'int': 4976} |
| `chromeGpuPssKb` | {'int': 4976} |
| `chromeOtherPssKb` | {'int': 4976} |
| `chromeProcesses` | {'int': 4976} |
| `chromeProfiles` | {'int': 4976} |
| `chromeRendererMaxPssKb` | {'int': 4976} |
| `chromeRendererPssKb` | {'int': 4976} |
| `chromeRenderers` | {'int': 4976} |
| `chromeTabs` | {'int': 4976} |
| `chromeTabsProbedProfiles` | {'int': 4976} |
| `chromeUtilityPssKb` | {'int': 4976} |
| `desktopPssKb` | {'int': 4976} |
| `hostPssKb` | {'int': 4976} |
| `initMode` | {'str': 4976} |
| `kind` | {'str': 4976} |
| `memAvailableKb` | {'int': 4976} |
| `memTotalKb` | {'int': 4976} |
| `memoryTuning` | {'bool': 4976} |
| `otherPssKb` | {'int': 4976} |
| `processes` | {'int': 4976} |
| `pssFallbackProcesses` | {'int': 4976} |
| `pssShmemKb` | {'int': 4976} |
| `shmemKb` | {'int': 4976} |
| `systemdProcesses` | {'int': 4976} |
| `systemdPssKb` | {'int': 4976} |
| `tmpfsDevShmKb` | {'int': 4976} |
| `tmpfsOtherKb` | {'int': 4976} |
| `tmpfsRunKb` | {'int': 4976} |
| `tmpfsRunUserKb` | {'int': 4976} |
| `tmpfsTailnetKb` | {'int': 4976} |
| `tmpfsTotalUsedKb` | {'int': 4976} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4976} |
| `boundedLogPssKb` | {'int': 4976} |
| `boxNodeOtherPssKb` | {'int': 4976} |
| `boxSystemPssKb` | {'int': 4976} |
| `cookiePersistPssKb` | {'int': 4976} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4976} |
| `desktopOtherPssKb` | {'int': 4976} |
| `egressTunnelPssKb` | {'int': 4976} |
| `execDaemonPrimaryPssKb` | {'int': 4976} |
| `execDaemonWindowProcesses` | {'int': 4976} |
| `execDaemonWindowPssKb` | {'int': 4976} |
| `exitWatchPssKb` | {'int': 4976} |
| `kind` | {'str': 4976} |
| `memoryTuning` | {'bool': 4976} |
| `memoryWatchPssKb` | {'int': 4976} |
| `picomPssKb` | {'int': 4976} |
| `playwrightServerPssKb` | {'int': 4976} |
| `playwrightWorkerPssKb` | {'int': 4976} |
| `sandHostPssKb` | {'int': 4976} |
| `sessionSyncPssKb` | {'int': 4976} |
| `storeFusePssKb` | {'int': 4976} |
| `supervisorPssKb` | {'int': 4976} |
| `systemdJournaldPssKb` | {'int': 4976} |
| `systemdOtherPssKb` | {'int': 4976} |
| `trustAnchorsPssKb` | {'int': 4976} |
| `uaGovernorPssKb` | {'int': 4976} |
| `unrecognizedNodeProcesses` | {'int': 4976} |
| `unrecognizedNodePssKb` | {'int': 4976} |
| `unrecognizedOtherPssKb` | {'int': 4976} |
| `webBotAuthPssKb` | {'int': 4976} |
| `websockifyPssKb` | {'int': 4976} |
| `windowRouterPssKb` | {'int': 4976} |
| `x11vncPssKb` | {'int': 4976} |
| `xfcePanelPssKb` | {'int': 4976} |
| `xfwm4PssKb` | {'int': 4976} |
| `xvfbPssKb` | {'int': 4976} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1056} |
| `kind` | {'str': 1056} |
| `source` | {'str': 1056} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4976 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
