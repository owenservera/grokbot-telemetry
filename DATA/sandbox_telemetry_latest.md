# sandbox_telemetry_parse — 2026-12-19 04:57:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6481761 lines=14065
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6323 |
| `process_role_sample` | 6323 |
| `store_fuse_start` | 1409 |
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
| `chromeBrowserPssKb` | {'int': 6323} |
| `chromeGpuPssKb` | {'int': 6323} |
| `chromeOtherPssKb` | {'int': 6323} |
| `chromeProcesses` | {'int': 6323} |
| `chromeProfiles` | {'int': 6323} |
| `chromeRendererMaxPssKb` | {'int': 6323} |
| `chromeRendererPssKb` | {'int': 6323} |
| `chromeRenderers` | {'int': 6323} |
| `chromeTabs` | {'int': 6323} |
| `chromeTabsProbedProfiles` | {'int': 6323} |
| `chromeUtilityPssKb` | {'int': 6323} |
| `desktopPssKb` | {'int': 6323} |
| `hostPssKb` | {'int': 6323} |
| `kind` | {'str': 6323} |
| `memAvailableKb` | {'int': 6323} |
| `memTotalKb` | {'int': 6323} |
| `otherPssKb` | {'int': 6323} |
| `processes` | {'int': 6323} |
| `pssFallbackProcesses` | {'int': 6323} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6323} |
| `boundedLogPssKb` | {'int': 6323} |
| `boxNodeOtherPssKb` | {'int': 6323} |
| `cookiePersistPssKb` | {'int': 6323} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6323} |
| `execDaemonWindowProcesses` | {'int': 6323} |
| `execDaemonWindowPssKb` | {'int': 6323} |
| `kind` | {'str': 6323} |
| `playwrightServerPssKb` | {'int': 6323} |
| `playwrightWorkerPssKb` | {'int': 6323} |
| `sandHostPssKb` | {'int': 6323} |
| `sessionSyncPssKb` | {'int': 6323} |
| `supervisorPssKb` | {'int': 6323} |
| `uaGovernorPssKb` | {'int': 6323} |
| `unrecognizedNodeProcesses` | {'int': 6323} |
| `unrecognizedNodePssKb` | {'int': 6323} |
| `webBotAuthPssKb` | {'int': 6323} |
| `windowRouterPssKb` | {'int': 6323} |
| `xfcePanelPssKb` | {'int': 6323} |
| `xvfbPssKb` | {'int': 6323} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1409} |
| `kind` | {'str': 1409} |
| `source` | {'str': 1409} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6323 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
