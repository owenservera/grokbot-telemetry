# sandbox_telemetry_parse — 2026-12-16 19:50:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3962008 lines=8633
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3863 |
| `process_role_sample` | 3863 |
| `store_fuse_start` | 897 |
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
| `chromeBrowserPssKb` | {'int': 3863} |
| `chromeGpuPssKb` | {'int': 3863} |
| `chromeOtherPssKb` | {'int': 3863} |
| `chromeProcesses` | {'int': 3863} |
| `chromeProfiles` | {'int': 3863} |
| `chromeRendererMaxPssKb` | {'int': 3863} |
| `chromeRendererPssKb` | {'int': 3863} |
| `chromeRenderers` | {'int': 3863} |
| `chromeTabs` | {'int': 3863} |
| `chromeTabsProbedProfiles` | {'int': 3863} |
| `chromeUtilityPssKb` | {'int': 3863} |
| `desktopPssKb` | {'int': 3863} |
| `hostPssKb` | {'int': 3863} |
| `kind` | {'str': 3863} |
| `memAvailableKb` | {'int': 3863} |
| `memTotalKb` | {'int': 3863} |
| `otherPssKb` | {'int': 3863} |
| `processes` | {'int': 3863} |
| `pssFallbackProcesses` | {'int': 3863} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3863} |
| `boundedLogPssKb` | {'int': 3863} |
| `boxNodeOtherPssKb` | {'int': 3863} |
| `cookiePersistPssKb` | {'int': 3863} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3863} |
| `execDaemonWindowProcesses` | {'int': 3863} |
| `execDaemonWindowPssKb` | {'int': 3863} |
| `kind` | {'str': 3863} |
| `playwrightServerPssKb` | {'int': 3863} |
| `playwrightWorkerPssKb` | {'int': 3863} |
| `sandHostPssKb` | {'int': 3863} |
| `sessionSyncPssKb` | {'int': 3863} |
| `supervisorPssKb` | {'int': 3863} |
| `uaGovernorPssKb` | {'int': 3863} |
| `unrecognizedNodeProcesses` | {'int': 3863} |
| `unrecognizedNodePssKb` | {'int': 3863} |
| `webBotAuthPssKb` | {'int': 3863} |
| `windowRouterPssKb` | {'int': 3863} |
| `xfcePanelPssKb` | {'int': 3863} |
| `xvfbPssKb` | {'int': 3863} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 897} |
| `kind` | {'str': 897} |
| `source` | {'str': 897} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3863 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
