# sandbox_telemetry_parse — 2026-12-15 20:58:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2956287 lines=6478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2883 |
| `process_role_sample` | 2883 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2883} |
| `chromeGpuPssKb` | {'int': 2883} |
| `chromeOtherPssKb` | {'int': 2883} |
| `chromeProcesses` | {'int': 2883} |
| `chromeProfiles` | {'int': 2883} |
| `chromeRendererMaxPssKb` | {'int': 2883} |
| `chromeRendererPssKb` | {'int': 2883} |
| `chromeRenderers` | {'int': 2883} |
| `chromeTabs` | {'int': 2883} |
| `chromeTabsProbedProfiles` | {'int': 2883} |
| `chromeUtilityPssKb` | {'int': 2883} |
| `desktopPssKb` | {'int': 2883} |
| `hostPssKb` | {'int': 2883} |
| `kind` | {'str': 2883} |
| `memAvailableKb` | {'int': 2883} |
| `memTotalKb` | {'int': 2883} |
| `otherPssKb` | {'int': 2883} |
| `processes` | {'int': 2883} |
| `pssFallbackProcesses` | {'int': 2883} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2883} |
| `boundedLogPssKb` | {'int': 2883} |
| `boxNodeOtherPssKb` | {'int': 2883} |
| `cookiePersistPssKb` | {'int': 2883} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2883} |
| `execDaemonWindowProcesses` | {'int': 2883} |
| `execDaemonWindowPssKb` | {'int': 2883} |
| `kind` | {'str': 2883} |
| `playwrightServerPssKb` | {'int': 2883} |
| `playwrightWorkerPssKb` | {'int': 2883} |
| `sandHostPssKb` | {'int': 2883} |
| `sessionSyncPssKb` | {'int': 2883} |
| `supervisorPssKb` | {'int': 2883} |
| `uaGovernorPssKb` | {'int': 2883} |
| `unrecognizedNodeProcesses` | {'int': 2883} |
| `unrecognizedNodePssKb` | {'int': 2883} |
| `webBotAuthPssKb` | {'int': 2883} |
| `windowRouterPssKb` | {'int': 2883} |
| `xfcePanelPssKb` | {'int': 2883} |
| `xvfbPssKb` | {'int': 2883} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2883 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
