# sandbox_telemetry_parse — 2026-12-18 16:03:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5935607 lines=12877
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5789 |
| `process_role_sample` | 5789 |
| `store_fuse_start` | 1289 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5789} |
| `chromeGpuPssKb` | {'int': 5789} |
| `chromeOtherPssKb` | {'int': 5789} |
| `chromeProcesses` | {'int': 5789} |
| `chromeProfiles` | {'int': 5789} |
| `chromeRendererMaxPssKb` | {'int': 5789} |
| `chromeRendererPssKb` | {'int': 5789} |
| `chromeRenderers` | {'int': 5789} |
| `chromeTabs` | {'int': 5789} |
| `chromeTabsProbedProfiles` | {'int': 5789} |
| `chromeUtilityPssKb` | {'int': 5789} |
| `desktopPssKb` | {'int': 5789} |
| `hostPssKb` | {'int': 5789} |
| `kind` | {'str': 5789} |
| `memAvailableKb` | {'int': 5789} |
| `memTotalKb` | {'int': 5789} |
| `otherPssKb` | {'int': 5789} |
| `processes` | {'int': 5789} |
| `pssFallbackProcesses` | {'int': 5789} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5789} |
| `boundedLogPssKb` | {'int': 5789} |
| `boxNodeOtherPssKb` | {'int': 5789} |
| `cookiePersistPssKb` | {'int': 5789} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5789} |
| `execDaemonWindowProcesses` | {'int': 5789} |
| `execDaemonWindowPssKb` | {'int': 5789} |
| `kind` | {'str': 5789} |
| `playwrightServerPssKb` | {'int': 5789} |
| `playwrightWorkerPssKb` | {'int': 5789} |
| `sandHostPssKb` | {'int': 5789} |
| `sessionSyncPssKb` | {'int': 5789} |
| `supervisorPssKb` | {'int': 5789} |
| `uaGovernorPssKb` | {'int': 5789} |
| `unrecognizedNodeProcesses` | {'int': 5789} |
| `unrecognizedNodePssKb` | {'int': 5789} |
| `webBotAuthPssKb` | {'int': 5789} |
| `windowRouterPssKb` | {'int': 5789} |
| `xfcePanelPssKb` | {'int': 5789} |
| `xvfbPssKb` | {'int': 5789} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1289} |
| `kind` | {'str': 1289} |
| `source` | {'str': 1289} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5789 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
