# sandbox_telemetry_parse — 2026-12-18 21:55:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6179432 lines=13411
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6027 |
| `process_role_sample` | 6027 |
| `store_fuse_start` | 1347 |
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
| `chromeBrowserPssKb` | {'int': 6027} |
| `chromeGpuPssKb` | {'int': 6027} |
| `chromeOtherPssKb` | {'int': 6027} |
| `chromeProcesses` | {'int': 6027} |
| `chromeProfiles` | {'int': 6027} |
| `chromeRendererMaxPssKb` | {'int': 6027} |
| `chromeRendererPssKb` | {'int': 6027} |
| `chromeRenderers` | {'int': 6027} |
| `chromeTabs` | {'int': 6027} |
| `chromeTabsProbedProfiles` | {'int': 6027} |
| `chromeUtilityPssKb` | {'int': 6027} |
| `desktopPssKb` | {'int': 6027} |
| `hostPssKb` | {'int': 6027} |
| `kind` | {'str': 6027} |
| `memAvailableKb` | {'int': 6027} |
| `memTotalKb` | {'int': 6027} |
| `otherPssKb` | {'int': 6027} |
| `processes` | {'int': 6027} |
| `pssFallbackProcesses` | {'int': 6027} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6027} |
| `boundedLogPssKb` | {'int': 6027} |
| `boxNodeOtherPssKb` | {'int': 6027} |
| `cookiePersistPssKb` | {'int': 6027} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6027} |
| `execDaemonWindowProcesses` | {'int': 6027} |
| `execDaemonWindowPssKb` | {'int': 6027} |
| `kind` | {'str': 6027} |
| `playwrightServerPssKb` | {'int': 6027} |
| `playwrightWorkerPssKb` | {'int': 6027} |
| `sandHostPssKb` | {'int': 6027} |
| `sessionSyncPssKb` | {'int': 6027} |
| `supervisorPssKb` | {'int': 6027} |
| `uaGovernorPssKb` | {'int': 6027} |
| `unrecognizedNodeProcesses` | {'int': 6027} |
| `unrecognizedNodePssKb` | {'int': 6027} |
| `webBotAuthPssKb` | {'int': 6027} |
| `windowRouterPssKb` | {'int': 6027} |
| `xfcePanelPssKb` | {'int': 6027} |
| `xvfbPssKb` | {'int': 6027} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1347} |
| `kind` | {'str': 1347} |
| `source` | {'str': 1347} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6027 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
