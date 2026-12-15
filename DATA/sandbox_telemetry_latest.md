# sandbox_telemetry_parse — 2026-12-15 17:06:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2780881 lines=6103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2712 |
| `process_role_sample` | 2712 |
| `store_fuse_start` | 669 |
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
| `chromeBrowserPssKb` | {'int': 2712} |
| `chromeGpuPssKb` | {'int': 2712} |
| `chromeOtherPssKb` | {'int': 2712} |
| `chromeProcesses` | {'int': 2712} |
| `chromeProfiles` | {'int': 2712} |
| `chromeRendererMaxPssKb` | {'int': 2712} |
| `chromeRendererPssKb` | {'int': 2712} |
| `chromeRenderers` | {'int': 2712} |
| `chromeTabs` | {'int': 2712} |
| `chromeTabsProbedProfiles` | {'int': 2712} |
| `chromeUtilityPssKb` | {'int': 2712} |
| `desktopPssKb` | {'int': 2712} |
| `hostPssKb` | {'int': 2712} |
| `kind` | {'str': 2712} |
| `memAvailableKb` | {'int': 2712} |
| `memTotalKb` | {'int': 2712} |
| `otherPssKb` | {'int': 2712} |
| `processes` | {'int': 2712} |
| `pssFallbackProcesses` | {'int': 2712} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2712} |
| `boundedLogPssKb` | {'int': 2712} |
| `boxNodeOtherPssKb` | {'int': 2712} |
| `cookiePersistPssKb` | {'int': 2712} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2712} |
| `execDaemonWindowProcesses` | {'int': 2712} |
| `execDaemonWindowPssKb` | {'int': 2712} |
| `kind` | {'str': 2712} |
| `playwrightServerPssKb` | {'int': 2712} |
| `playwrightWorkerPssKb` | {'int': 2712} |
| `sandHostPssKb` | {'int': 2712} |
| `sessionSyncPssKb` | {'int': 2712} |
| `supervisorPssKb` | {'int': 2712} |
| `uaGovernorPssKb` | {'int': 2712} |
| `unrecognizedNodeProcesses` | {'int': 2712} |
| `unrecognizedNodePssKb` | {'int': 2712} |
| `webBotAuthPssKb` | {'int': 2712} |
| `windowRouterPssKb` | {'int': 2712} |
| `xfcePanelPssKb` | {'int': 2712} |
| `xvfbPssKb` | {'int': 2712} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 669} |
| `kind` | {'str': 669} |
| `source` | {'str': 669} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2712 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
