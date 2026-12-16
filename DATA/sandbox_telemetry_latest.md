# sandbox_telemetry_parse — 2026-12-16 11:33:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3583949 lines=7830
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3494 |
| `process_role_sample` | 3494 |
| `store_fuse_start` | 832 |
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
| `chromeBrowserPssKb` | {'int': 3494} |
| `chromeGpuPssKb` | {'int': 3494} |
| `chromeOtherPssKb` | {'int': 3494} |
| `chromeProcesses` | {'int': 3494} |
| `chromeProfiles` | {'int': 3494} |
| `chromeRendererMaxPssKb` | {'int': 3494} |
| `chromeRendererPssKb` | {'int': 3494} |
| `chromeRenderers` | {'int': 3494} |
| `chromeTabs` | {'int': 3494} |
| `chromeTabsProbedProfiles` | {'int': 3494} |
| `chromeUtilityPssKb` | {'int': 3494} |
| `desktopPssKb` | {'int': 3494} |
| `hostPssKb` | {'int': 3494} |
| `kind` | {'str': 3494} |
| `memAvailableKb` | {'int': 3494} |
| `memTotalKb` | {'int': 3494} |
| `otherPssKb` | {'int': 3494} |
| `processes` | {'int': 3494} |
| `pssFallbackProcesses` | {'int': 3494} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3494} |
| `boundedLogPssKb` | {'int': 3494} |
| `boxNodeOtherPssKb` | {'int': 3494} |
| `cookiePersistPssKb` | {'int': 3494} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3494} |
| `execDaemonWindowProcesses` | {'int': 3494} |
| `execDaemonWindowPssKb` | {'int': 3494} |
| `kind` | {'str': 3494} |
| `playwrightServerPssKb` | {'int': 3494} |
| `playwrightWorkerPssKb` | {'int': 3494} |
| `sandHostPssKb` | {'int': 3494} |
| `sessionSyncPssKb` | {'int': 3494} |
| `supervisorPssKb` | {'int': 3494} |
| `uaGovernorPssKb` | {'int': 3494} |
| `unrecognizedNodeProcesses` | {'int': 3494} |
| `unrecognizedNodePssKb` | {'int': 3494} |
| `webBotAuthPssKb` | {'int': 3494} |
| `windowRouterPssKb` | {'int': 3494} |
| `xfcePanelPssKb` | {'int': 3494} |
| `xvfbPssKb` | {'int': 3494} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 832} |
| `kind` | {'str': 832} |
| `source` | {'str': 832} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3494 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
