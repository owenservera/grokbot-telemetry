# sandbox_telemetry_parse — 2026-12-19 00:21:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6283658 lines=13637
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6129 |
| `process_role_sample` | 6129 |
| `store_fuse_start` | 1369 |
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
| `chromeBrowserPssKb` | {'int': 6129} |
| `chromeGpuPssKb` | {'int': 6129} |
| `chromeOtherPssKb` | {'int': 6129} |
| `chromeProcesses` | {'int': 6129} |
| `chromeProfiles` | {'int': 6129} |
| `chromeRendererMaxPssKb` | {'int': 6129} |
| `chromeRendererPssKb` | {'int': 6129} |
| `chromeRenderers` | {'int': 6129} |
| `chromeTabs` | {'int': 6129} |
| `chromeTabsProbedProfiles` | {'int': 6129} |
| `chromeUtilityPssKb` | {'int': 6129} |
| `desktopPssKb` | {'int': 6129} |
| `hostPssKb` | {'int': 6129} |
| `kind` | {'str': 6129} |
| `memAvailableKb` | {'int': 6129} |
| `memTotalKb` | {'int': 6129} |
| `otherPssKb` | {'int': 6129} |
| `processes` | {'int': 6129} |
| `pssFallbackProcesses` | {'int': 6129} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6129} |
| `boundedLogPssKb` | {'int': 6129} |
| `boxNodeOtherPssKb` | {'int': 6129} |
| `cookiePersistPssKb` | {'int': 6129} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6129} |
| `execDaemonWindowProcesses` | {'int': 6129} |
| `execDaemonWindowPssKb` | {'int': 6129} |
| `kind` | {'str': 6129} |
| `playwrightServerPssKb` | {'int': 6129} |
| `playwrightWorkerPssKb` | {'int': 6129} |
| `sandHostPssKb` | {'int': 6129} |
| `sessionSyncPssKb` | {'int': 6129} |
| `supervisorPssKb` | {'int': 6129} |
| `uaGovernorPssKb` | {'int': 6129} |
| `unrecognizedNodeProcesses` | {'int': 6129} |
| `unrecognizedNodePssKb` | {'int': 6129} |
| `webBotAuthPssKb` | {'int': 6129} |
| `windowRouterPssKb` | {'int': 6129} |
| `xfcePanelPssKb` | {'int': 6129} |
| `xvfbPssKb` | {'int': 6129} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1369} |
| `kind` | {'str': 1369} |
| `source` | {'str': 1369} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6129 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
