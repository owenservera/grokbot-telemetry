# sandbox_telemetry_parse — 2026-12-18 10:35:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5722248 lines=12407
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5581 |
| `process_role_sample` | 5581 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5581} |
| `chromeGpuPssKb` | {'int': 5581} |
| `chromeOtherPssKb` | {'int': 5581} |
| `chromeProcesses` | {'int': 5581} |
| `chromeProfiles` | {'int': 5581} |
| `chromeRendererMaxPssKb` | {'int': 5581} |
| `chromeRendererPssKb` | {'int': 5581} |
| `chromeRenderers` | {'int': 5581} |
| `chromeTabs` | {'int': 5581} |
| `chromeTabsProbedProfiles` | {'int': 5581} |
| `chromeUtilityPssKb` | {'int': 5581} |
| `desktopPssKb` | {'int': 5581} |
| `hostPssKb` | {'int': 5581} |
| `kind` | {'str': 5581} |
| `memAvailableKb` | {'int': 5581} |
| `memTotalKb` | {'int': 5581} |
| `otherPssKb` | {'int': 5581} |
| `processes` | {'int': 5581} |
| `pssFallbackProcesses` | {'int': 5581} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5581} |
| `boundedLogPssKb` | {'int': 5581} |
| `boxNodeOtherPssKb` | {'int': 5581} |
| `cookiePersistPssKb` | {'int': 5581} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5581} |
| `execDaemonWindowProcesses` | {'int': 5581} |
| `execDaemonWindowPssKb` | {'int': 5581} |
| `kind` | {'str': 5581} |
| `playwrightServerPssKb` | {'int': 5581} |
| `playwrightWorkerPssKb` | {'int': 5581} |
| `sandHostPssKb` | {'int': 5581} |
| `sessionSyncPssKb` | {'int': 5581} |
| `supervisorPssKb` | {'int': 5581} |
| `uaGovernorPssKb` | {'int': 5581} |
| `unrecognizedNodeProcesses` | {'int': 5581} |
| `unrecognizedNodePssKb` | {'int': 5581} |
| `webBotAuthPssKb` | {'int': 5581} |
| `windowRouterPssKb` | {'int': 5581} |
| `xfcePanelPssKb` | {'int': 5581} |
| `xvfbPssKb` | {'int': 5581} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5581 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
