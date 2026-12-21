# sandbox_telemetry_parse — 2026-12-21 17:09:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6745539 lines=14632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6581 |
| `process_role_sample` | 6581 |
| `store_fuse_start` | 1458 |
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
| `chromeBrowserPssKb` | {'int': 6581} |
| `chromeGpuPssKb` | {'int': 6581} |
| `chromeOtherPssKb` | {'int': 6581} |
| `chromeProcesses` | {'int': 6581} |
| `chromeProfiles` | {'int': 6581} |
| `chromeRendererMaxPssKb` | {'int': 6581} |
| `chromeRendererPssKb` | {'int': 6581} |
| `chromeRenderers` | {'int': 6581} |
| `chromeTabs` | {'int': 6581} |
| `chromeTabsProbedProfiles` | {'int': 6581} |
| `chromeUtilityPssKb` | {'int': 6581} |
| `desktopPssKb` | {'int': 6581} |
| `hostPssKb` | {'int': 6581} |
| `kind` | {'str': 6581} |
| `memAvailableKb` | {'int': 6581} |
| `memTotalKb` | {'int': 6581} |
| `otherPssKb` | {'int': 6581} |
| `processes` | {'int': 6581} |
| `pssFallbackProcesses` | {'int': 6581} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6581} |
| `boundedLogPssKb` | {'int': 6581} |
| `boxNodeOtherPssKb` | {'int': 6581} |
| `cookiePersistPssKb` | {'int': 6581} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6581} |
| `execDaemonWindowProcesses` | {'int': 6581} |
| `execDaemonWindowPssKb` | {'int': 6581} |
| `kind` | {'str': 6581} |
| `playwrightServerPssKb` | {'int': 6581} |
| `playwrightWorkerPssKb` | {'int': 6581} |
| `sandHostPssKb` | {'int': 6581} |
| `sessionSyncPssKb` | {'int': 6581} |
| `supervisorPssKb` | {'int': 6581} |
| `uaGovernorPssKb` | {'int': 6581} |
| `unrecognizedNodeProcesses` | {'int': 6581} |
| `unrecognizedNodePssKb` | {'int': 6581} |
| `webBotAuthPssKb` | {'int': 6581} |
| `windowRouterPssKb` | {'int': 6581} |
| `xfcePanelPssKb` | {'int': 6581} |
| `xvfbPssKb` | {'int': 6581} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1458} |
| `kind` | {'str': 1458} |
| `source` | {'str': 1458} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6581 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
