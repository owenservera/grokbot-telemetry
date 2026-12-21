# sandbox_telemetry_parse — 2026-12-21 14:59:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6648748 lines=14426
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6486 |
| `process_role_sample` | 6486 |
| `store_fuse_start` | 1442 |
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
| `chromeBrowserPssKb` | {'int': 6486} |
| `chromeGpuPssKb` | {'int': 6486} |
| `chromeOtherPssKb` | {'int': 6486} |
| `chromeProcesses` | {'int': 6486} |
| `chromeProfiles` | {'int': 6486} |
| `chromeRendererMaxPssKb` | {'int': 6486} |
| `chromeRendererPssKb` | {'int': 6486} |
| `chromeRenderers` | {'int': 6486} |
| `chromeTabs` | {'int': 6486} |
| `chromeTabsProbedProfiles` | {'int': 6486} |
| `chromeUtilityPssKb` | {'int': 6486} |
| `desktopPssKb` | {'int': 6486} |
| `hostPssKb` | {'int': 6486} |
| `kind` | {'str': 6486} |
| `memAvailableKb` | {'int': 6486} |
| `memTotalKb` | {'int': 6486} |
| `otherPssKb` | {'int': 6486} |
| `processes` | {'int': 6486} |
| `pssFallbackProcesses` | {'int': 6486} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6486} |
| `boundedLogPssKb` | {'int': 6486} |
| `boxNodeOtherPssKb` | {'int': 6486} |
| `cookiePersistPssKb` | {'int': 6486} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6486} |
| `execDaemonWindowProcesses` | {'int': 6486} |
| `execDaemonWindowPssKb` | {'int': 6486} |
| `kind` | {'str': 6486} |
| `playwrightServerPssKb` | {'int': 6486} |
| `playwrightWorkerPssKb` | {'int': 6486} |
| `sandHostPssKb` | {'int': 6486} |
| `sessionSyncPssKb` | {'int': 6486} |
| `supervisorPssKb` | {'int': 6486} |
| `uaGovernorPssKb` | {'int': 6486} |
| `unrecognizedNodeProcesses` | {'int': 6486} |
| `unrecognizedNodePssKb` | {'int': 6486} |
| `webBotAuthPssKb` | {'int': 6486} |
| `windowRouterPssKb` | {'int': 6486} |
| `xfcePanelPssKb` | {'int': 6486} |
| `xvfbPssKb` | {'int': 6486} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1442} |
| `kind` | {'str': 1442} |
| `source` | {'str': 1442} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6486 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
