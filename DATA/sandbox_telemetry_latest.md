# sandbox_telemetry_parse — 2026-12-17 06:21:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4449318 lines=9676
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4338 |
| `process_role_sample` | 4338 |
| `store_fuse_start` | 990 |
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
| `chromeBrowserPssKb` | {'int': 4338} |
| `chromeGpuPssKb` | {'int': 4338} |
| `chromeOtherPssKb` | {'int': 4338} |
| `chromeProcesses` | {'int': 4338} |
| `chromeProfiles` | {'int': 4338} |
| `chromeRendererMaxPssKb` | {'int': 4338} |
| `chromeRendererPssKb` | {'int': 4338} |
| `chromeRenderers` | {'int': 4338} |
| `chromeTabs` | {'int': 4338} |
| `chromeTabsProbedProfiles` | {'int': 4338} |
| `chromeUtilityPssKb` | {'int': 4338} |
| `desktopPssKb` | {'int': 4338} |
| `hostPssKb` | {'int': 4338} |
| `kind` | {'str': 4338} |
| `memAvailableKb` | {'int': 4338} |
| `memTotalKb` | {'int': 4338} |
| `otherPssKb` | {'int': 4338} |
| `processes` | {'int': 4338} |
| `pssFallbackProcesses` | {'int': 4338} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4338} |
| `boundedLogPssKb` | {'int': 4338} |
| `boxNodeOtherPssKb` | {'int': 4338} |
| `cookiePersistPssKb` | {'int': 4338} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4338} |
| `execDaemonWindowProcesses` | {'int': 4338} |
| `execDaemonWindowPssKb` | {'int': 4338} |
| `kind` | {'str': 4338} |
| `playwrightServerPssKb` | {'int': 4338} |
| `playwrightWorkerPssKb` | {'int': 4338} |
| `sandHostPssKb` | {'int': 4338} |
| `sessionSyncPssKb` | {'int': 4338} |
| `supervisorPssKb` | {'int': 4338} |
| `uaGovernorPssKb` | {'int': 4338} |
| `unrecognizedNodeProcesses` | {'int': 4338} |
| `unrecognizedNodePssKb` | {'int': 4338} |
| `webBotAuthPssKb` | {'int': 4338} |
| `windowRouterPssKb` | {'int': 4338} |
| `xfcePanelPssKb` | {'int': 4338} |
| `xvfbPssKb` | {'int': 4338} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 990} |
| `kind` | {'str': 990} |
| `source` | {'str': 990} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4338 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
