# sandbox_telemetry_parse — 2026-12-15 08:24:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2410344 lines=5292
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2352 |
| `process_role_sample` | 2352 |
| `store_fuse_start` | 580 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2352} |
| `chromeGpuPssKb` | {'int': 2352} |
| `chromeOtherPssKb` | {'int': 2352} |
| `chromeProcesses` | {'int': 2352} |
| `chromeProfiles` | {'int': 2352} |
| `chromeRendererMaxPssKb` | {'int': 2352} |
| `chromeRendererPssKb` | {'int': 2352} |
| `chromeRenderers` | {'int': 2352} |
| `chromeTabs` | {'int': 2352} |
| `chromeTabsProbedProfiles` | {'int': 2352} |
| `chromeUtilityPssKb` | {'int': 2352} |
| `desktopPssKb` | {'int': 2352} |
| `hostPssKb` | {'int': 2352} |
| `kind` | {'str': 2352} |
| `memAvailableKb` | {'int': 2352} |
| `memTotalKb` | {'int': 2352} |
| `otherPssKb` | {'int': 2352} |
| `processes` | {'int': 2352} |
| `pssFallbackProcesses` | {'int': 2352} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2352} |
| `boundedLogPssKb` | {'int': 2352} |
| `boxNodeOtherPssKb` | {'int': 2352} |
| `cookiePersistPssKb` | {'int': 2352} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2352} |
| `execDaemonWindowProcesses` | {'int': 2352} |
| `execDaemonWindowPssKb` | {'int': 2352} |
| `kind` | {'str': 2352} |
| `playwrightServerPssKb` | {'int': 2352} |
| `playwrightWorkerPssKb` | {'int': 2352} |
| `sandHostPssKb` | {'int': 2352} |
| `sessionSyncPssKb` | {'int': 2352} |
| `supervisorPssKb` | {'int': 2352} |
| `uaGovernorPssKb` | {'int': 2352} |
| `unrecognizedNodeProcesses` | {'int': 2352} |
| `unrecognizedNodePssKb` | {'int': 2352} |
| `webBotAuthPssKb` | {'int': 2352} |
| `windowRouterPssKb` | {'int': 2352} |
| `xfcePanelPssKb` | {'int': 2352} |
| `xvfbPssKb` | {'int': 2352} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 580} |
| `kind` | {'str': 580} |
| `source` | {'str': 580} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2352 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
