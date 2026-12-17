# sandbox_telemetry_parse — 2026-12-17 18:33:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5015472 lines=10887
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4890 |
| `process_role_sample` | 4890 |
| `store_fuse_start` | 1097 |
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
| `chromeBrowserPssKb` | {'int': 4890} |
| `chromeGpuPssKb` | {'int': 4890} |
| `chromeOtherPssKb` | {'int': 4890} |
| `chromeProcesses` | {'int': 4890} |
| `chromeProfiles` | {'int': 4890} |
| `chromeRendererMaxPssKb` | {'int': 4890} |
| `chromeRendererPssKb` | {'int': 4890} |
| `chromeRenderers` | {'int': 4890} |
| `chromeTabs` | {'int': 4890} |
| `chromeTabsProbedProfiles` | {'int': 4890} |
| `chromeUtilityPssKb` | {'int': 4890} |
| `desktopPssKb` | {'int': 4890} |
| `hostPssKb` | {'int': 4890} |
| `kind` | {'str': 4890} |
| `memAvailableKb` | {'int': 4890} |
| `memTotalKb` | {'int': 4890} |
| `otherPssKb` | {'int': 4890} |
| `processes` | {'int': 4890} |
| `pssFallbackProcesses` | {'int': 4890} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4890} |
| `boundedLogPssKb` | {'int': 4890} |
| `boxNodeOtherPssKb` | {'int': 4890} |
| `cookiePersistPssKb` | {'int': 4890} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4890} |
| `execDaemonWindowProcesses` | {'int': 4890} |
| `execDaemonWindowPssKb` | {'int': 4890} |
| `kind` | {'str': 4890} |
| `playwrightServerPssKb` | {'int': 4890} |
| `playwrightWorkerPssKb` | {'int': 4890} |
| `sandHostPssKb` | {'int': 4890} |
| `sessionSyncPssKb` | {'int': 4890} |
| `supervisorPssKb` | {'int': 4890} |
| `uaGovernorPssKb` | {'int': 4890} |
| `unrecognizedNodeProcesses` | {'int': 4890} |
| `unrecognizedNodePssKb` | {'int': 4890} |
| `webBotAuthPssKb` | {'int': 4890} |
| `windowRouterPssKb` | {'int': 4890} |
| `xfcePanelPssKb` | {'int': 4890} |
| `xvfbPssKb` | {'int': 4890} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1097} |
| `kind` | {'str': 1097} |
| `source` | {'str': 1097} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4890 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
