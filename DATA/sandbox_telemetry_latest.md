# sandbox_telemetry_parse — 2026-12-14 23:48:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2038623 lines=4488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1990 |
| `process_role_sample` | 1990 |
| `store_fuse_start` | 500 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1990} |
| `chromeGpuPssKb` | {'int': 1990} |
| `chromeOtherPssKb` | {'int': 1990} |
| `chromeProcesses` | {'int': 1990} |
| `chromeProfiles` | {'int': 1990} |
| `chromeRendererMaxPssKb` | {'int': 1990} |
| `chromeRendererPssKb` | {'int': 1990} |
| `chromeRenderers` | {'int': 1990} |
| `chromeTabs` | {'int': 1990} |
| `chromeTabsProbedProfiles` | {'int': 1990} |
| `chromeUtilityPssKb` | {'int': 1990} |
| `desktopPssKb` | {'int': 1990} |
| `hostPssKb` | {'int': 1990} |
| `kind` | {'str': 1990} |
| `memAvailableKb` | {'int': 1990} |
| `memTotalKb` | {'int': 1990} |
| `otherPssKb` | {'int': 1990} |
| `processes` | {'int': 1990} |
| `pssFallbackProcesses` | {'int': 1990} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1990} |
| `boundedLogPssKb` | {'int': 1990} |
| `boxNodeOtherPssKb` | {'int': 1990} |
| `cookiePersistPssKb` | {'int': 1990} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1990} |
| `execDaemonWindowProcesses` | {'int': 1990} |
| `execDaemonWindowPssKb` | {'int': 1990} |
| `kind` | {'str': 1990} |
| `playwrightServerPssKb` | {'int': 1990} |
| `playwrightWorkerPssKb` | {'int': 1990} |
| `sandHostPssKb` | {'int': 1990} |
| `sessionSyncPssKb` | {'int': 1990} |
| `supervisorPssKb` | {'int': 1990} |
| `uaGovernorPssKb` | {'int': 1990} |
| `unrecognizedNodeProcesses` | {'int': 1990} |
| `unrecognizedNodePssKb` | {'int': 1990} |
| `webBotAuthPssKb` | {'int': 1990} |
| `windowRouterPssKb` | {'int': 1990} |
| `xfcePanelPssKb` | {'int': 1990} |
| `xvfbPssKb` | {'int': 1990} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 500} |
| `kind` | {'str': 500} |
| `source` | {'str': 500} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1990 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
