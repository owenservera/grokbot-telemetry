# sandbox_telemetry_parse — 2026-12-18 22:43:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6217023 lines=13490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6064 |
| `process_role_sample` | 6064 |
| `store_fuse_start` | 1352 |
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
| `chromeBrowserPssKb` | {'int': 6064} |
| `chromeGpuPssKb` | {'int': 6064} |
| `chromeOtherPssKb` | {'int': 6064} |
| `chromeProcesses` | {'int': 6064} |
| `chromeProfiles` | {'int': 6064} |
| `chromeRendererMaxPssKb` | {'int': 6064} |
| `chromeRendererPssKb` | {'int': 6064} |
| `chromeRenderers` | {'int': 6064} |
| `chromeTabs` | {'int': 6064} |
| `chromeTabsProbedProfiles` | {'int': 6064} |
| `chromeUtilityPssKb` | {'int': 6064} |
| `desktopPssKb` | {'int': 6064} |
| `hostPssKb` | {'int': 6064} |
| `kind` | {'str': 6064} |
| `memAvailableKb` | {'int': 6064} |
| `memTotalKb` | {'int': 6064} |
| `otherPssKb` | {'int': 6064} |
| `processes` | {'int': 6064} |
| `pssFallbackProcesses` | {'int': 6064} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6064} |
| `boundedLogPssKb` | {'int': 6064} |
| `boxNodeOtherPssKb` | {'int': 6064} |
| `cookiePersistPssKb` | {'int': 6064} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6064} |
| `execDaemonWindowProcesses` | {'int': 6064} |
| `execDaemonWindowPssKb` | {'int': 6064} |
| `kind` | {'str': 6064} |
| `playwrightServerPssKb` | {'int': 6064} |
| `playwrightWorkerPssKb` | {'int': 6064} |
| `sandHostPssKb` | {'int': 6064} |
| `sessionSyncPssKb` | {'int': 6064} |
| `supervisorPssKb` | {'int': 6064} |
| `uaGovernorPssKb` | {'int': 6064} |
| `unrecognizedNodeProcesses` | {'int': 6064} |
| `unrecognizedNodePssKb` | {'int': 6064} |
| `webBotAuthPssKb` | {'int': 6064} |
| `windowRouterPssKb` | {'int': 6064} |
| `xfcePanelPssKb` | {'int': 6064} |
| `xvfbPssKb` | {'int': 6064} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1352} |
| `kind` | {'str': 1352} |
| `source` | {'str': 1352} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6064 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
