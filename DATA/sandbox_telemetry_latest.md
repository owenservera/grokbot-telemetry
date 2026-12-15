# sandbox_telemetry_parse — 2026-12-15 03:18:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2190301 lines=4813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2138 |
| `process_role_sample` | 2138 |
| `store_fuse_start` | 529 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2138} |
| `chromeGpuPssKb` | {'int': 2138} |
| `chromeOtherPssKb` | {'int': 2138} |
| `chromeProcesses` | {'int': 2138} |
| `chromeProfiles` | {'int': 2138} |
| `chromeRendererMaxPssKb` | {'int': 2138} |
| `chromeRendererPssKb` | {'int': 2138} |
| `chromeRenderers` | {'int': 2138} |
| `chromeTabs` | {'int': 2138} |
| `chromeTabsProbedProfiles` | {'int': 2138} |
| `chromeUtilityPssKb` | {'int': 2138} |
| `desktopPssKb` | {'int': 2138} |
| `hostPssKb` | {'int': 2138} |
| `kind` | {'str': 2138} |
| `memAvailableKb` | {'int': 2138} |
| `memTotalKb` | {'int': 2138} |
| `otherPssKb` | {'int': 2138} |
| `processes` | {'int': 2138} |
| `pssFallbackProcesses` | {'int': 2138} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2138} |
| `boundedLogPssKb` | {'int': 2138} |
| `boxNodeOtherPssKb` | {'int': 2138} |
| `cookiePersistPssKb` | {'int': 2138} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2138} |
| `execDaemonWindowProcesses` | {'int': 2138} |
| `execDaemonWindowPssKb` | {'int': 2138} |
| `kind` | {'str': 2138} |
| `playwrightServerPssKb` | {'int': 2138} |
| `playwrightWorkerPssKb` | {'int': 2138} |
| `sandHostPssKb` | {'int': 2138} |
| `sessionSyncPssKb` | {'int': 2138} |
| `supervisorPssKb` | {'int': 2138} |
| `uaGovernorPssKb` | {'int': 2138} |
| `unrecognizedNodeProcesses` | {'int': 2138} |
| `unrecognizedNodePssKb` | {'int': 2138} |
| `webBotAuthPssKb` | {'int': 2138} |
| `windowRouterPssKb` | {'int': 2138} |
| `xfcePanelPssKb` | {'int': 2138} |
| `xvfbPssKb` | {'int': 2138} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 529} |
| `kind` | {'str': 529} |
| `source` | {'str': 529} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2138 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
