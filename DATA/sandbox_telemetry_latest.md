# sandbox_telemetry_parse — 2026-12-17 06:47:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4468904 lines=9719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4357 |
| `process_role_sample` | 4357 |
| `store_fuse_start` | 995 |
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
| `chromeBrowserPssKb` | {'int': 4357} |
| `chromeGpuPssKb` | {'int': 4357} |
| `chromeOtherPssKb` | {'int': 4357} |
| `chromeProcesses` | {'int': 4357} |
| `chromeProfiles` | {'int': 4357} |
| `chromeRendererMaxPssKb` | {'int': 4357} |
| `chromeRendererPssKb` | {'int': 4357} |
| `chromeRenderers` | {'int': 4357} |
| `chromeTabs` | {'int': 4357} |
| `chromeTabsProbedProfiles` | {'int': 4357} |
| `chromeUtilityPssKb` | {'int': 4357} |
| `desktopPssKb` | {'int': 4357} |
| `hostPssKb` | {'int': 4357} |
| `kind` | {'str': 4357} |
| `memAvailableKb` | {'int': 4357} |
| `memTotalKb` | {'int': 4357} |
| `otherPssKb` | {'int': 4357} |
| `processes` | {'int': 4357} |
| `pssFallbackProcesses` | {'int': 4357} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4357} |
| `boundedLogPssKb` | {'int': 4357} |
| `boxNodeOtherPssKb` | {'int': 4357} |
| `cookiePersistPssKb` | {'int': 4357} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4357} |
| `execDaemonWindowProcesses` | {'int': 4357} |
| `execDaemonWindowPssKb` | {'int': 4357} |
| `kind` | {'str': 4357} |
| `playwrightServerPssKb` | {'int': 4357} |
| `playwrightWorkerPssKb` | {'int': 4357} |
| `sandHostPssKb` | {'int': 4357} |
| `sessionSyncPssKb` | {'int': 4357} |
| `supervisorPssKb` | {'int': 4357} |
| `uaGovernorPssKb` | {'int': 4357} |
| `unrecognizedNodeProcesses` | {'int': 4357} |
| `unrecognizedNodePssKb` | {'int': 4357} |
| `webBotAuthPssKb` | {'int': 4357} |
| `windowRouterPssKb` | {'int': 4357} |
| `xfcePanelPssKb` | {'int': 4357} |
| `xvfbPssKb` | {'int': 4357} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 995} |
| `kind` | {'str': 995} |
| `source` | {'str': 995} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4357 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
