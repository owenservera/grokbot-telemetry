# sandbox_telemetry_parse — 2026-12-17 21:10:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5128748 lines=11136
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5000 |
| `process_role_sample` | 5000 |
| `store_fuse_start` | 1126 |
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
| `chromeBrowserPssKb` | {'int': 5000} |
| `chromeGpuPssKb` | {'int': 5000} |
| `chromeOtherPssKb` | {'int': 5000} |
| `chromeProcesses` | {'int': 5000} |
| `chromeProfiles` | {'int': 5000} |
| `chromeRendererMaxPssKb` | {'int': 5000} |
| `chromeRendererPssKb` | {'int': 5000} |
| `chromeRenderers` | {'int': 5000} |
| `chromeTabs` | {'int': 5000} |
| `chromeTabsProbedProfiles` | {'int': 5000} |
| `chromeUtilityPssKb` | {'int': 5000} |
| `desktopPssKb` | {'int': 5000} |
| `hostPssKb` | {'int': 5000} |
| `kind` | {'str': 5000} |
| `memAvailableKb` | {'int': 5000} |
| `memTotalKb` | {'int': 5000} |
| `otherPssKb` | {'int': 5000} |
| `processes` | {'int': 5000} |
| `pssFallbackProcesses` | {'int': 5000} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5000} |
| `boundedLogPssKb` | {'int': 5000} |
| `boxNodeOtherPssKb` | {'int': 5000} |
| `cookiePersistPssKb` | {'int': 5000} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5000} |
| `execDaemonWindowProcesses` | {'int': 5000} |
| `execDaemonWindowPssKb` | {'int': 5000} |
| `kind` | {'str': 5000} |
| `playwrightServerPssKb` | {'int': 5000} |
| `playwrightWorkerPssKb` | {'int': 5000} |
| `sandHostPssKb` | {'int': 5000} |
| `sessionSyncPssKb` | {'int': 5000} |
| `supervisorPssKb` | {'int': 5000} |
| `uaGovernorPssKb` | {'int': 5000} |
| `unrecognizedNodeProcesses` | {'int': 5000} |
| `unrecognizedNodePssKb` | {'int': 5000} |
| `webBotAuthPssKb` | {'int': 5000} |
| `windowRouterPssKb` | {'int': 5000} |
| `xfcePanelPssKb` | {'int': 5000} |
| `xvfbPssKb` | {'int': 5000} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1126} |
| `kind` | {'str': 1126} |
| `source` | {'str': 1126} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5000 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
