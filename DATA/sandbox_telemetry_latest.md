# sandbox_telemetry_parse — 2026-12-22 04:33:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7236904 lines=15694
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7062 |
| `process_role_sample` | 7062 |
| `store_fuse_start` | 1558 |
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
| `chromeBrowserPssKb` | {'int': 7062} |
| `chromeGpuPssKb` | {'int': 7062} |
| `chromeOtherPssKb` | {'int': 7062} |
| `chromeProcesses` | {'int': 7062} |
| `chromeProfiles` | {'int': 7062} |
| `chromeRendererMaxPssKb` | {'int': 7062} |
| `chromeRendererPssKb` | {'int': 7062} |
| `chromeRenderers` | {'int': 7062} |
| `chromeTabs` | {'int': 7062} |
| `chromeTabsProbedProfiles` | {'int': 7062} |
| `chromeUtilityPssKb` | {'int': 7062} |
| `desktopPssKb` | {'int': 7062} |
| `hostPssKb` | {'int': 7062} |
| `kind` | {'str': 7062} |
| `memAvailableKb` | {'int': 7062} |
| `memTotalKb` | {'int': 7062} |
| `otherPssKb` | {'int': 7062} |
| `processes` | {'int': 7062} |
| `pssFallbackProcesses` | {'int': 7062} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7062} |
| `boundedLogPssKb` | {'int': 7062} |
| `boxNodeOtherPssKb` | {'int': 7062} |
| `cookiePersistPssKb` | {'int': 7062} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7062} |
| `execDaemonWindowProcesses` | {'int': 7062} |
| `execDaemonWindowPssKb` | {'int': 7062} |
| `kind` | {'str': 7062} |
| `playwrightServerPssKb` | {'int': 7062} |
| `playwrightWorkerPssKb` | {'int': 7062} |
| `sandHostPssKb` | {'int': 7062} |
| `sessionSyncPssKb` | {'int': 7062} |
| `supervisorPssKb` | {'int': 7062} |
| `uaGovernorPssKb` | {'int': 7062} |
| `unrecognizedNodeProcesses` | {'int': 7062} |
| `unrecognizedNodePssKb` | {'int': 7062} |
| `webBotAuthPssKb` | {'int': 7062} |
| `windowRouterPssKb` | {'int': 7062} |
| `xfcePanelPssKb` | {'int': 7062} |
| `xvfbPssKb` | {'int': 7062} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1558} |
| `kind` | {'str': 1558} |
| `source` | {'str': 1558} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7062 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
