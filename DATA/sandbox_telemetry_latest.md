# sandbox_telemetry_parse — 2026-12-18 04:27:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5449964 lines=11823
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5314 |
| `process_role_sample` | 5314 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5314} |
| `chromeGpuPssKb` | {'int': 5314} |
| `chromeOtherPssKb` | {'int': 5314} |
| `chromeProcesses` | {'int': 5314} |
| `chromeProfiles` | {'int': 5314} |
| `chromeRendererMaxPssKb` | {'int': 5314} |
| `chromeRendererPssKb` | {'int': 5314} |
| `chromeRenderers` | {'int': 5314} |
| `chromeTabs` | {'int': 5314} |
| `chromeTabsProbedProfiles` | {'int': 5314} |
| `chromeUtilityPssKb` | {'int': 5314} |
| `desktopPssKb` | {'int': 5314} |
| `hostPssKb` | {'int': 5314} |
| `kind` | {'str': 5314} |
| `memAvailableKb` | {'int': 5314} |
| `memTotalKb` | {'int': 5314} |
| `otherPssKb` | {'int': 5314} |
| `processes` | {'int': 5314} |
| `pssFallbackProcesses` | {'int': 5314} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5314} |
| `boundedLogPssKb` | {'int': 5314} |
| `boxNodeOtherPssKb` | {'int': 5314} |
| `cookiePersistPssKb` | {'int': 5314} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5314} |
| `execDaemonWindowProcesses` | {'int': 5314} |
| `execDaemonWindowPssKb` | {'int': 5314} |
| `kind` | {'str': 5314} |
| `playwrightServerPssKb` | {'int': 5314} |
| `playwrightWorkerPssKb` | {'int': 5314} |
| `sandHostPssKb` | {'int': 5314} |
| `sessionSyncPssKb` | {'int': 5314} |
| `supervisorPssKb` | {'int': 5314} |
| `uaGovernorPssKb` | {'int': 5314} |
| `unrecognizedNodeProcesses` | {'int': 5314} |
| `unrecognizedNodePssKb` | {'int': 5314} |
| `webBotAuthPssKb` | {'int': 5314} |
| `windowRouterPssKb` | {'int': 5314} |
| `xfcePanelPssKb` | {'int': 5314} |
| `xvfbPssKb` | {'int': 5314} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5314 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
