# sandbox_telemetry_parse — 2026-12-18 13:30:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5839339 lines=12666
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5695 |
| `process_role_sample` | 5695 |
| `store_fuse_start` | 1266 |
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
| `chromeBrowserPssKb` | {'int': 5695} |
| `chromeGpuPssKb` | {'int': 5695} |
| `chromeOtherPssKb` | {'int': 5695} |
| `chromeProcesses` | {'int': 5695} |
| `chromeProfiles` | {'int': 5695} |
| `chromeRendererMaxPssKb` | {'int': 5695} |
| `chromeRendererPssKb` | {'int': 5695} |
| `chromeRenderers` | {'int': 5695} |
| `chromeTabs` | {'int': 5695} |
| `chromeTabsProbedProfiles` | {'int': 5695} |
| `chromeUtilityPssKb` | {'int': 5695} |
| `desktopPssKb` | {'int': 5695} |
| `hostPssKb` | {'int': 5695} |
| `kind` | {'str': 5695} |
| `memAvailableKb` | {'int': 5695} |
| `memTotalKb` | {'int': 5695} |
| `otherPssKb` | {'int': 5695} |
| `processes` | {'int': 5695} |
| `pssFallbackProcesses` | {'int': 5695} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5695} |
| `boundedLogPssKb` | {'int': 5695} |
| `boxNodeOtherPssKb` | {'int': 5695} |
| `cookiePersistPssKb` | {'int': 5695} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5695} |
| `execDaemonWindowProcesses` | {'int': 5695} |
| `execDaemonWindowPssKb` | {'int': 5695} |
| `kind` | {'str': 5695} |
| `playwrightServerPssKb` | {'int': 5695} |
| `playwrightWorkerPssKb` | {'int': 5695} |
| `sandHostPssKb` | {'int': 5695} |
| `sessionSyncPssKb` | {'int': 5695} |
| `supervisorPssKb` | {'int': 5695} |
| `uaGovernorPssKb` | {'int': 5695} |
| `unrecognizedNodeProcesses` | {'int': 5695} |
| `unrecognizedNodePssKb` | {'int': 5695} |
| `webBotAuthPssKb` | {'int': 5695} |
| `windowRouterPssKb` | {'int': 5695} |
| `xfcePanelPssKb` | {'int': 5695} |
| `xvfbPssKb` | {'int': 5695} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1266} |
| `kind` | {'str': 1266} |
| `source` | {'str': 1266} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5695 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
