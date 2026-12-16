# sandbox_telemetry_parse — 2026-12-16 08:03:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3433414 lines=7511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3347 |
| `process_role_sample` | 3347 |
| `store_fuse_start` | 807 |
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
| `chromeBrowserPssKb` | {'int': 3347} |
| `chromeGpuPssKb` | {'int': 3347} |
| `chromeOtherPssKb` | {'int': 3347} |
| `chromeProcesses` | {'int': 3347} |
| `chromeProfiles` | {'int': 3347} |
| `chromeRendererMaxPssKb` | {'int': 3347} |
| `chromeRendererPssKb` | {'int': 3347} |
| `chromeRenderers` | {'int': 3347} |
| `chromeTabs` | {'int': 3347} |
| `chromeTabsProbedProfiles` | {'int': 3347} |
| `chromeUtilityPssKb` | {'int': 3347} |
| `desktopPssKb` | {'int': 3347} |
| `hostPssKb` | {'int': 3347} |
| `kind` | {'str': 3347} |
| `memAvailableKb` | {'int': 3347} |
| `memTotalKb` | {'int': 3347} |
| `otherPssKb` | {'int': 3347} |
| `processes` | {'int': 3347} |
| `pssFallbackProcesses` | {'int': 3347} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3347} |
| `boundedLogPssKb` | {'int': 3347} |
| `boxNodeOtherPssKb` | {'int': 3347} |
| `cookiePersistPssKb` | {'int': 3347} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3347} |
| `execDaemonWindowProcesses` | {'int': 3347} |
| `execDaemonWindowPssKb` | {'int': 3347} |
| `kind` | {'str': 3347} |
| `playwrightServerPssKb` | {'int': 3347} |
| `playwrightWorkerPssKb` | {'int': 3347} |
| `sandHostPssKb` | {'int': 3347} |
| `sessionSyncPssKb` | {'int': 3347} |
| `supervisorPssKb` | {'int': 3347} |
| `uaGovernorPssKb` | {'int': 3347} |
| `unrecognizedNodeProcesses` | {'int': 3347} |
| `unrecognizedNodePssKb` | {'int': 3347} |
| `webBotAuthPssKb` | {'int': 3347} |
| `windowRouterPssKb` | {'int': 3347} |
| `xfcePanelPssKb` | {'int': 3347} |
| `xvfbPssKb` | {'int': 3347} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 807} |
| `kind` | {'str': 807} |
| `source` | {'str': 807} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3347 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
