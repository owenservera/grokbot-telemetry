# sandbox_telemetry_parse — 2026-12-19 14:28:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6555373 lines=14225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6395 |
| `process_role_sample` | 6395 |
| `store_fuse_start` | 1425 |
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
| `chromeBrowserPssKb` | {'int': 6395} |
| `chromeGpuPssKb` | {'int': 6395} |
| `chromeOtherPssKb` | {'int': 6395} |
| `chromeProcesses` | {'int': 6395} |
| `chromeProfiles` | {'int': 6395} |
| `chromeRendererMaxPssKb` | {'int': 6395} |
| `chromeRendererPssKb` | {'int': 6395} |
| `chromeRenderers` | {'int': 6395} |
| `chromeTabs` | {'int': 6395} |
| `chromeTabsProbedProfiles` | {'int': 6395} |
| `chromeUtilityPssKb` | {'int': 6395} |
| `desktopPssKb` | {'int': 6395} |
| `hostPssKb` | {'int': 6395} |
| `kind` | {'str': 6395} |
| `memAvailableKb` | {'int': 6395} |
| `memTotalKb` | {'int': 6395} |
| `otherPssKb` | {'int': 6395} |
| `processes` | {'int': 6395} |
| `pssFallbackProcesses` | {'int': 6395} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6395} |
| `boundedLogPssKb` | {'int': 6395} |
| `boxNodeOtherPssKb` | {'int': 6395} |
| `cookiePersistPssKb` | {'int': 6395} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6395} |
| `execDaemonWindowProcesses` | {'int': 6395} |
| `execDaemonWindowPssKb` | {'int': 6395} |
| `kind` | {'str': 6395} |
| `playwrightServerPssKb` | {'int': 6395} |
| `playwrightWorkerPssKb` | {'int': 6395} |
| `sandHostPssKb` | {'int': 6395} |
| `sessionSyncPssKb` | {'int': 6395} |
| `supervisorPssKb` | {'int': 6395} |
| `uaGovernorPssKb` | {'int': 6395} |
| `unrecognizedNodeProcesses` | {'int': 6395} |
| `unrecognizedNodePssKb` | {'int': 6395} |
| `webBotAuthPssKb` | {'int': 6395} |
| `windowRouterPssKb` | {'int': 6395} |
| `xfcePanelPssKb` | {'int': 6395} |
| `xvfbPssKb` | {'int': 6395} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1425} |
| `kind` | {'str': 1425} |
| `source` | {'str': 1425} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6395 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
