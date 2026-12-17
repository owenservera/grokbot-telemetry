# sandbox_telemetry_parse — 2026-12-17 03:51:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4336285 lines=9432
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4228 |
| `process_role_sample` | 4228 |
| `store_fuse_start` | 966 |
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
| `chromeBrowserPssKb` | {'int': 4228} |
| `chromeGpuPssKb` | {'int': 4228} |
| `chromeOtherPssKb` | {'int': 4228} |
| `chromeProcesses` | {'int': 4228} |
| `chromeProfiles` | {'int': 4228} |
| `chromeRendererMaxPssKb` | {'int': 4228} |
| `chromeRendererPssKb` | {'int': 4228} |
| `chromeRenderers` | {'int': 4228} |
| `chromeTabs` | {'int': 4228} |
| `chromeTabsProbedProfiles` | {'int': 4228} |
| `chromeUtilityPssKb` | {'int': 4228} |
| `desktopPssKb` | {'int': 4228} |
| `hostPssKb` | {'int': 4228} |
| `kind` | {'str': 4228} |
| `memAvailableKb` | {'int': 4228} |
| `memTotalKb` | {'int': 4228} |
| `otherPssKb` | {'int': 4228} |
| `processes` | {'int': 4228} |
| `pssFallbackProcesses` | {'int': 4228} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4228} |
| `boundedLogPssKb` | {'int': 4228} |
| `boxNodeOtherPssKb` | {'int': 4228} |
| `cookiePersistPssKb` | {'int': 4228} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4228} |
| `execDaemonWindowProcesses` | {'int': 4228} |
| `execDaemonWindowPssKb` | {'int': 4228} |
| `kind` | {'str': 4228} |
| `playwrightServerPssKb` | {'int': 4228} |
| `playwrightWorkerPssKb` | {'int': 4228} |
| `sandHostPssKb` | {'int': 4228} |
| `sessionSyncPssKb` | {'int': 4228} |
| `supervisorPssKb` | {'int': 4228} |
| `uaGovernorPssKb` | {'int': 4228} |
| `unrecognizedNodeProcesses` | {'int': 4228} |
| `unrecognizedNodePssKb` | {'int': 4228} |
| `webBotAuthPssKb` | {'int': 4228} |
| `windowRouterPssKb` | {'int': 4228} |
| `xfcePanelPssKb` | {'int': 4228} |
| `xvfbPssKb` | {'int': 4228} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 966} |
| `kind` | {'str': 966} |
| `source` | {'str': 966} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4228 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
