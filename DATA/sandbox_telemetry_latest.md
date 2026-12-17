# sandbox_telemetry_parse — 2026-12-17 20:47:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5111281 lines=11098
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4983 |
| `process_role_sample` | 4983 |
| `store_fuse_start` | 1122 |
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
| `chromeBrowserPssKb` | {'int': 4983} |
| `chromeGpuPssKb` | {'int': 4983} |
| `chromeOtherPssKb` | {'int': 4983} |
| `chromeProcesses` | {'int': 4983} |
| `chromeProfiles` | {'int': 4983} |
| `chromeRendererMaxPssKb` | {'int': 4983} |
| `chromeRendererPssKb` | {'int': 4983} |
| `chromeRenderers` | {'int': 4983} |
| `chromeTabs` | {'int': 4983} |
| `chromeTabsProbedProfiles` | {'int': 4983} |
| `chromeUtilityPssKb` | {'int': 4983} |
| `desktopPssKb` | {'int': 4983} |
| `hostPssKb` | {'int': 4983} |
| `kind` | {'str': 4983} |
| `memAvailableKb` | {'int': 4983} |
| `memTotalKb` | {'int': 4983} |
| `otherPssKb` | {'int': 4983} |
| `processes` | {'int': 4983} |
| `pssFallbackProcesses` | {'int': 4983} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4983} |
| `boundedLogPssKb` | {'int': 4983} |
| `boxNodeOtherPssKb` | {'int': 4983} |
| `cookiePersistPssKb` | {'int': 4983} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4983} |
| `execDaemonWindowProcesses` | {'int': 4983} |
| `execDaemonWindowPssKb` | {'int': 4983} |
| `kind` | {'str': 4983} |
| `playwrightServerPssKb` | {'int': 4983} |
| `playwrightWorkerPssKb` | {'int': 4983} |
| `sandHostPssKb` | {'int': 4983} |
| `sessionSyncPssKb` | {'int': 4983} |
| `supervisorPssKb` | {'int': 4983} |
| `uaGovernorPssKb` | {'int': 4983} |
| `unrecognizedNodeProcesses` | {'int': 4983} |
| `unrecognizedNodePssKb` | {'int': 4983} |
| `webBotAuthPssKb` | {'int': 4983} |
| `windowRouterPssKb` | {'int': 4983} |
| `xfcePanelPssKb` | {'int': 4983} |
| `xvfbPssKb` | {'int': 4983} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1122} |
| `kind` | {'str': 1122} |
| `source` | {'str': 1122} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4983 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
