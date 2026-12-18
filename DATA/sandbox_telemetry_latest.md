# sandbox_telemetry_parse — 2026-12-18 20:24:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6113005 lines=13267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5962 |
| `process_role_sample` | 5962 |
| `store_fuse_start` | 1333 |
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
| `chromeBrowserPssKb` | {'int': 5962} |
| `chromeGpuPssKb` | {'int': 5962} |
| `chromeOtherPssKb` | {'int': 5962} |
| `chromeProcesses` | {'int': 5962} |
| `chromeProfiles` | {'int': 5962} |
| `chromeRendererMaxPssKb` | {'int': 5962} |
| `chromeRendererPssKb` | {'int': 5962} |
| `chromeRenderers` | {'int': 5962} |
| `chromeTabs` | {'int': 5962} |
| `chromeTabsProbedProfiles` | {'int': 5962} |
| `chromeUtilityPssKb` | {'int': 5962} |
| `desktopPssKb` | {'int': 5962} |
| `hostPssKb` | {'int': 5962} |
| `kind` | {'str': 5962} |
| `memAvailableKb` | {'int': 5962} |
| `memTotalKb` | {'int': 5962} |
| `otherPssKb` | {'int': 5962} |
| `processes` | {'int': 5962} |
| `pssFallbackProcesses` | {'int': 5962} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5962} |
| `boundedLogPssKb` | {'int': 5962} |
| `boxNodeOtherPssKb` | {'int': 5962} |
| `cookiePersistPssKb` | {'int': 5962} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5962} |
| `execDaemonWindowProcesses` | {'int': 5962} |
| `execDaemonWindowPssKb` | {'int': 5962} |
| `kind` | {'str': 5962} |
| `playwrightServerPssKb` | {'int': 5962} |
| `playwrightWorkerPssKb` | {'int': 5962} |
| `sandHostPssKb` | {'int': 5962} |
| `sessionSyncPssKb` | {'int': 5962} |
| `supervisorPssKb` | {'int': 5962} |
| `uaGovernorPssKb` | {'int': 5962} |
| `unrecognizedNodeProcesses` | {'int': 5962} |
| `unrecognizedNodePssKb` | {'int': 5962} |
| `webBotAuthPssKb` | {'int': 5962} |
| `windowRouterPssKb` | {'int': 5962} |
| `xfcePanelPssKb` | {'int': 5962} |
| `xvfbPssKb` | {'int': 5962} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1333} |
| `kind` | {'str': 1333} |
| `source` | {'str': 1333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5962 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
