# sandbox_telemetry_parse — 2026-12-17 16:45:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4934463 lines=10714
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4811 |
| `process_role_sample` | 4811 |
| `store_fuse_start` | 1082 |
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
| `chromeBrowserPssKb` | {'int': 4811} |
| `chromeGpuPssKb` | {'int': 4811} |
| `chromeOtherPssKb` | {'int': 4811} |
| `chromeProcesses` | {'int': 4811} |
| `chromeProfiles` | {'int': 4811} |
| `chromeRendererMaxPssKb` | {'int': 4811} |
| `chromeRendererPssKb` | {'int': 4811} |
| `chromeRenderers` | {'int': 4811} |
| `chromeTabs` | {'int': 4811} |
| `chromeTabsProbedProfiles` | {'int': 4811} |
| `chromeUtilityPssKb` | {'int': 4811} |
| `desktopPssKb` | {'int': 4811} |
| `hostPssKb` | {'int': 4811} |
| `kind` | {'str': 4811} |
| `memAvailableKb` | {'int': 4811} |
| `memTotalKb` | {'int': 4811} |
| `otherPssKb` | {'int': 4811} |
| `processes` | {'int': 4811} |
| `pssFallbackProcesses` | {'int': 4811} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4811} |
| `boundedLogPssKb` | {'int': 4811} |
| `boxNodeOtherPssKb` | {'int': 4811} |
| `cookiePersistPssKb` | {'int': 4811} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4811} |
| `execDaemonWindowProcesses` | {'int': 4811} |
| `execDaemonWindowPssKb` | {'int': 4811} |
| `kind` | {'str': 4811} |
| `playwrightServerPssKb` | {'int': 4811} |
| `playwrightWorkerPssKb` | {'int': 4811} |
| `sandHostPssKb` | {'int': 4811} |
| `sessionSyncPssKb` | {'int': 4811} |
| `supervisorPssKb` | {'int': 4811} |
| `uaGovernorPssKb` | {'int': 4811} |
| `unrecognizedNodeProcesses` | {'int': 4811} |
| `unrecognizedNodePssKb` | {'int': 4811} |
| `webBotAuthPssKb` | {'int': 4811} |
| `windowRouterPssKb` | {'int': 4811} |
| `xfcePanelPssKb` | {'int': 4811} |
| `xvfbPssKb` | {'int': 4811} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1082} |
| `kind` | {'str': 1082} |
| `source` | {'str': 1082} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4811 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
