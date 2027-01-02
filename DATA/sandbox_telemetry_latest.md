# sandbox_telemetry_parse — 2027-01-02 09:33:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7543622 lines=10776
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4866 |
| `process_role_sample` | 4866 |
| `store_fuse_start` | 1032 |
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
| `chromeBrowserPssKb` | {'int': 4866} |
| `chromeGpuPssKb` | {'int': 4866} |
| `chromeOtherPssKb` | {'int': 4866} |
| `chromeProcesses` | {'int': 4866} |
| `chromeProfiles` | {'int': 4866} |
| `chromeRendererMaxPssKb` | {'int': 4866} |
| `chromeRendererPssKb` | {'int': 4866} |
| `chromeRenderers` | {'int': 4866} |
| `chromeTabs` | {'int': 4866} |
| `chromeTabsProbedProfiles` | {'int': 4866} |
| `chromeUtilityPssKb` | {'int': 4866} |
| `desktopPssKb` | {'int': 4866} |
| `hostPssKb` | {'int': 4866} |
| `initMode` | {'str': 4866} |
| `kind` | {'str': 4866} |
| `memAvailableKb` | {'int': 4866} |
| `memTotalKb` | {'int': 4866} |
| `memoryTuning` | {'bool': 4866} |
| `otherPssKb` | {'int': 4866} |
| `processes` | {'int': 4866} |
| `pssFallbackProcesses` | {'int': 4866} |
| `pssShmemKb` | {'int': 4866} |
| `shmemKb` | {'int': 4866} |
| `systemdProcesses` | {'int': 4866} |
| `systemdPssKb` | {'int': 4866} |
| `tmpfsDevShmKb` | {'int': 4866} |
| `tmpfsOtherKb` | {'int': 4866} |
| `tmpfsRunKb` | {'int': 4866} |
| `tmpfsRunUserKb` | {'int': 4866} |
| `tmpfsTailnetKb` | {'int': 4866} |
| `tmpfsTotalUsedKb` | {'int': 4866} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4866} |
| `boundedLogPssKb` | {'int': 4866} |
| `boxNodeOtherPssKb` | {'int': 4866} |
| `boxSystemPssKb` | {'int': 4866} |
| `cookiePersistPssKb` | {'int': 4866} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4866} |
| `desktopOtherPssKb` | {'int': 4866} |
| `egressTunnelPssKb` | {'int': 4866} |
| `execDaemonPrimaryPssKb` | {'int': 4866} |
| `execDaemonWindowProcesses` | {'int': 4866} |
| `execDaemonWindowPssKb` | {'int': 4866} |
| `exitWatchPssKb` | {'int': 4866} |
| `kind` | {'str': 4866} |
| `memoryTuning` | {'bool': 4866} |
| `memoryWatchPssKb` | {'int': 4866} |
| `picomPssKb` | {'int': 4866} |
| `playwrightServerPssKb` | {'int': 4866} |
| `playwrightWorkerPssKb` | {'int': 4866} |
| `sandHostPssKb` | {'int': 4866} |
| `sessionSyncPssKb` | {'int': 4866} |
| `storeFusePssKb` | {'int': 4866} |
| `supervisorPssKb` | {'int': 4866} |
| `systemdJournaldPssKb` | {'int': 4866} |
| `systemdOtherPssKb` | {'int': 4866} |
| `trustAnchorsPssKb` | {'int': 4866} |
| `uaGovernorPssKb` | {'int': 4866} |
| `unrecognizedNodeProcesses` | {'int': 4866} |
| `unrecognizedNodePssKb` | {'int': 4866} |
| `unrecognizedOtherPssKb` | {'int': 4866} |
| `webBotAuthPssKb` | {'int': 4866} |
| `websockifyPssKb` | {'int': 4866} |
| `windowRouterPssKb` | {'int': 4866} |
| `x11vncPssKb` | {'int': 4866} |
| `xfcePanelPssKb` | {'int': 4866} |
| `xfwm4PssKb` | {'int': 4866} |
| `xvfbPssKb` | {'int': 4866} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1032} |
| `kind` | {'str': 1032} |
| `source` | {'str': 1032} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4866 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
