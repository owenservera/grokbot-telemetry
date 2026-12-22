# sandbox_telemetry_parse — 2026-12-22 11:20:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7507126 lines=16284
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7325 |
| `process_role_sample` | 7325 |
| `store_fuse_start` | 1622 |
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
| `chromeBrowserPssKb` | {'int': 7325} |
| `chromeGpuPssKb` | {'int': 7325} |
| `chromeOtherPssKb` | {'int': 7325} |
| `chromeProcesses` | {'int': 7325} |
| `chromeProfiles` | {'int': 7325} |
| `chromeRendererMaxPssKb` | {'int': 7325} |
| `chromeRendererPssKb` | {'int': 7325} |
| `chromeRenderers` | {'int': 7325} |
| `chromeTabs` | {'int': 7325} |
| `chromeTabsProbedProfiles` | {'int': 7325} |
| `chromeUtilityPssKb` | {'int': 7325} |
| `desktopPssKb` | {'int': 7325} |
| `hostPssKb` | {'int': 7325} |
| `kind` | {'str': 7325} |
| `memAvailableKb` | {'int': 7325} |
| `memTotalKb` | {'int': 7325} |
| `otherPssKb` | {'int': 7325} |
| `processes` | {'int': 7325} |
| `pssFallbackProcesses` | {'int': 7325} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7325} |
| `boundedLogPssKb` | {'int': 7325} |
| `boxNodeOtherPssKb` | {'int': 7325} |
| `cookiePersistPssKb` | {'int': 7325} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7325} |
| `execDaemonWindowProcesses` | {'int': 7325} |
| `execDaemonWindowPssKb` | {'int': 7325} |
| `kind` | {'str': 7325} |
| `playwrightServerPssKb` | {'int': 7325} |
| `playwrightWorkerPssKb` | {'int': 7325} |
| `sandHostPssKb` | {'int': 7325} |
| `sessionSyncPssKb` | {'int': 7325} |
| `supervisorPssKb` | {'int': 7325} |
| `uaGovernorPssKb` | {'int': 7325} |
| `unrecognizedNodeProcesses` | {'int': 7325} |
| `unrecognizedNodePssKb` | {'int': 7325} |
| `webBotAuthPssKb` | {'int': 7325} |
| `windowRouterPssKb` | {'int': 7325} |
| `xfcePanelPssKb` | {'int': 7325} |
| `xvfbPssKb` | {'int': 7325} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1622} |
| `kind` | {'str': 1622} |
| `source` | {'str': 1622} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7325 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
