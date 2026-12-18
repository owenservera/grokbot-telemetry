# sandbox_telemetry_parse — 2026-12-18 07:13:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5567498 lines=12078
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5429 |
| `process_role_sample` | 5429 |
| `store_fuse_start` | 1210 |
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
| `chromeBrowserPssKb` | {'int': 5429} |
| `chromeGpuPssKb` | {'int': 5429} |
| `chromeOtherPssKb` | {'int': 5429} |
| `chromeProcesses` | {'int': 5429} |
| `chromeProfiles` | {'int': 5429} |
| `chromeRendererMaxPssKb` | {'int': 5429} |
| `chromeRendererPssKb` | {'int': 5429} |
| `chromeRenderers` | {'int': 5429} |
| `chromeTabs` | {'int': 5429} |
| `chromeTabsProbedProfiles` | {'int': 5429} |
| `chromeUtilityPssKb` | {'int': 5429} |
| `desktopPssKb` | {'int': 5429} |
| `hostPssKb` | {'int': 5429} |
| `kind` | {'str': 5429} |
| `memAvailableKb` | {'int': 5429} |
| `memTotalKb` | {'int': 5429} |
| `otherPssKb` | {'int': 5429} |
| `processes` | {'int': 5429} |
| `pssFallbackProcesses` | {'int': 5429} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5429} |
| `boundedLogPssKb` | {'int': 5429} |
| `boxNodeOtherPssKb` | {'int': 5429} |
| `cookiePersistPssKb` | {'int': 5429} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5429} |
| `execDaemonWindowProcesses` | {'int': 5429} |
| `execDaemonWindowPssKb` | {'int': 5429} |
| `kind` | {'str': 5429} |
| `playwrightServerPssKb` | {'int': 5429} |
| `playwrightWorkerPssKb` | {'int': 5429} |
| `sandHostPssKb` | {'int': 5429} |
| `sessionSyncPssKb` | {'int': 5429} |
| `supervisorPssKb` | {'int': 5429} |
| `uaGovernorPssKb` | {'int': 5429} |
| `unrecognizedNodeProcesses` | {'int': 5429} |
| `unrecognizedNodePssKb` | {'int': 5429} |
| `webBotAuthPssKb` | {'int': 5429} |
| `windowRouterPssKb` | {'int': 5429} |
| `xfcePanelPssKb` | {'int': 5429} |
| `xvfbPssKb` | {'int': 5429} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1210} |
| `kind` | {'str': 1210} |
| `source` | {'str': 1210} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5429 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
