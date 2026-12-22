# sandbox_telemetry_parse — 2026-12-22 11:16:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7503004 lines=16275
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7321 |
| `process_role_sample` | 7321 |
| `store_fuse_start` | 1621 |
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
| `chromeBrowserPssKb` | {'int': 7321} |
| `chromeGpuPssKb` | {'int': 7321} |
| `chromeOtherPssKb` | {'int': 7321} |
| `chromeProcesses` | {'int': 7321} |
| `chromeProfiles` | {'int': 7321} |
| `chromeRendererMaxPssKb` | {'int': 7321} |
| `chromeRendererPssKb` | {'int': 7321} |
| `chromeRenderers` | {'int': 7321} |
| `chromeTabs` | {'int': 7321} |
| `chromeTabsProbedProfiles` | {'int': 7321} |
| `chromeUtilityPssKb` | {'int': 7321} |
| `desktopPssKb` | {'int': 7321} |
| `hostPssKb` | {'int': 7321} |
| `kind` | {'str': 7321} |
| `memAvailableKb` | {'int': 7321} |
| `memTotalKb` | {'int': 7321} |
| `otherPssKb` | {'int': 7321} |
| `processes` | {'int': 7321} |
| `pssFallbackProcesses` | {'int': 7321} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7321} |
| `boundedLogPssKb` | {'int': 7321} |
| `boxNodeOtherPssKb` | {'int': 7321} |
| `cookiePersistPssKb` | {'int': 7321} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7321} |
| `execDaemonWindowProcesses` | {'int': 7321} |
| `execDaemonWindowPssKb` | {'int': 7321} |
| `kind` | {'str': 7321} |
| `playwrightServerPssKb` | {'int': 7321} |
| `playwrightWorkerPssKb` | {'int': 7321} |
| `sandHostPssKb` | {'int': 7321} |
| `sessionSyncPssKb` | {'int': 7321} |
| `supervisorPssKb` | {'int': 7321} |
| `uaGovernorPssKb` | {'int': 7321} |
| `unrecognizedNodeProcesses` | {'int': 7321} |
| `unrecognizedNodePssKb` | {'int': 7321} |
| `webBotAuthPssKb` | {'int': 7321} |
| `windowRouterPssKb` | {'int': 7321} |
| `xfcePanelPssKb` | {'int': 7321} |
| `xvfbPssKb` | {'int': 7321} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1621} |
| `kind` | {'str': 1621} |
| `source` | {'str': 1621} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7321 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
