# sandbox_telemetry_parse — 2026-12-18 20:17:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6108908 lines=13258
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5958 |
| `process_role_sample` | 5958 |
| `store_fuse_start` | 1332 |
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
| `chromeBrowserPssKb` | {'int': 5958} |
| `chromeGpuPssKb` | {'int': 5958} |
| `chromeOtherPssKb` | {'int': 5958} |
| `chromeProcesses` | {'int': 5958} |
| `chromeProfiles` | {'int': 5958} |
| `chromeRendererMaxPssKb` | {'int': 5958} |
| `chromeRendererPssKb` | {'int': 5958} |
| `chromeRenderers` | {'int': 5958} |
| `chromeTabs` | {'int': 5958} |
| `chromeTabsProbedProfiles` | {'int': 5958} |
| `chromeUtilityPssKb` | {'int': 5958} |
| `desktopPssKb` | {'int': 5958} |
| `hostPssKb` | {'int': 5958} |
| `kind` | {'str': 5958} |
| `memAvailableKb` | {'int': 5958} |
| `memTotalKb` | {'int': 5958} |
| `otherPssKb` | {'int': 5958} |
| `processes` | {'int': 5958} |
| `pssFallbackProcesses` | {'int': 5958} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5958} |
| `boundedLogPssKb` | {'int': 5958} |
| `boxNodeOtherPssKb` | {'int': 5958} |
| `cookiePersistPssKb` | {'int': 5958} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5958} |
| `execDaemonWindowProcesses` | {'int': 5958} |
| `execDaemonWindowPssKb` | {'int': 5958} |
| `kind` | {'str': 5958} |
| `playwrightServerPssKb` | {'int': 5958} |
| `playwrightWorkerPssKb` | {'int': 5958} |
| `sandHostPssKb` | {'int': 5958} |
| `sessionSyncPssKb` | {'int': 5958} |
| `supervisorPssKb` | {'int': 5958} |
| `uaGovernorPssKb` | {'int': 5958} |
| `unrecognizedNodeProcesses` | {'int': 5958} |
| `unrecognizedNodePssKb` | {'int': 5958} |
| `webBotAuthPssKb` | {'int': 5958} |
| `windowRouterPssKb` | {'int': 5958} |
| `xfcePanelPssKb` | {'int': 5958} |
| `xvfbPssKb` | {'int': 5958} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1332} |
| `kind` | {'str': 1332} |
| `source` | {'str': 1332} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5958 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
