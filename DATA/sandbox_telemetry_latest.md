# sandbox_telemetry_parse — 2026-12-22 17:45:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7770408 lines=16855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7581 |
| `process_role_sample` | 7581 |
| `store_fuse_start` | 1681 |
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
| `chromeBrowserPssKb` | {'int': 7581} |
| `chromeGpuPssKb` | {'int': 7581} |
| `chromeOtherPssKb` | {'int': 7581} |
| `chromeProcesses` | {'int': 7581} |
| `chromeProfiles` | {'int': 7581} |
| `chromeRendererMaxPssKb` | {'int': 7581} |
| `chromeRendererPssKb` | {'int': 7581} |
| `chromeRenderers` | {'int': 7581} |
| `chromeTabs` | {'int': 7581} |
| `chromeTabsProbedProfiles` | {'int': 7581} |
| `chromeUtilityPssKb` | {'int': 7581} |
| `desktopPssKb` | {'int': 7581} |
| `hostPssKb` | {'int': 7581} |
| `kind` | {'str': 7581} |
| `memAvailableKb` | {'int': 7581} |
| `memTotalKb` | {'int': 7581} |
| `otherPssKb` | {'int': 7581} |
| `processes` | {'int': 7581} |
| `pssFallbackProcesses` | {'int': 7581} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7581} |
| `boundedLogPssKb` | {'int': 7581} |
| `boxNodeOtherPssKb` | {'int': 7581} |
| `cookiePersistPssKb` | {'int': 7581} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7581} |
| `execDaemonWindowProcesses` | {'int': 7581} |
| `execDaemonWindowPssKb` | {'int': 7581} |
| `kind` | {'str': 7581} |
| `playwrightServerPssKb` | {'int': 7581} |
| `playwrightWorkerPssKb` | {'int': 7581} |
| `sandHostPssKb` | {'int': 7581} |
| `sessionSyncPssKb` | {'int': 7581} |
| `supervisorPssKb` | {'int': 7581} |
| `uaGovernorPssKb` | {'int': 7581} |
| `unrecognizedNodeProcesses` | {'int': 7581} |
| `unrecognizedNodePssKb` | {'int': 7581} |
| `webBotAuthPssKb` | {'int': 7581} |
| `windowRouterPssKb` | {'int': 7581} |
| `xfcePanelPssKb` | {'int': 7581} |
| `xvfbPssKb` | {'int': 7581} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1681} |
| `kind` | {'str': 1681} |
| `source` | {'str': 1681} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7581 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
