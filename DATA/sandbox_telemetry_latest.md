# sandbox_telemetry_parse — 2026-12-17 07:28:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4501706 lines=9789
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4389 |
| `process_role_sample` | 4389 |
| `store_fuse_start` | 1001 |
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
| `chromeBrowserPssKb` | {'int': 4389} |
| `chromeGpuPssKb` | {'int': 4389} |
| `chromeOtherPssKb` | {'int': 4389} |
| `chromeProcesses` | {'int': 4389} |
| `chromeProfiles` | {'int': 4389} |
| `chromeRendererMaxPssKb` | {'int': 4389} |
| `chromeRendererPssKb` | {'int': 4389} |
| `chromeRenderers` | {'int': 4389} |
| `chromeTabs` | {'int': 4389} |
| `chromeTabsProbedProfiles` | {'int': 4389} |
| `chromeUtilityPssKb` | {'int': 4389} |
| `desktopPssKb` | {'int': 4389} |
| `hostPssKb` | {'int': 4389} |
| `kind` | {'str': 4389} |
| `memAvailableKb` | {'int': 4389} |
| `memTotalKb` | {'int': 4389} |
| `otherPssKb` | {'int': 4389} |
| `processes` | {'int': 4389} |
| `pssFallbackProcesses` | {'int': 4389} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4389} |
| `boundedLogPssKb` | {'int': 4389} |
| `boxNodeOtherPssKb` | {'int': 4389} |
| `cookiePersistPssKb` | {'int': 4389} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4389} |
| `execDaemonWindowProcesses` | {'int': 4389} |
| `execDaemonWindowPssKb` | {'int': 4389} |
| `kind` | {'str': 4389} |
| `playwrightServerPssKb` | {'int': 4389} |
| `playwrightWorkerPssKb` | {'int': 4389} |
| `sandHostPssKb` | {'int': 4389} |
| `sessionSyncPssKb` | {'int': 4389} |
| `supervisorPssKb` | {'int': 4389} |
| `uaGovernorPssKb` | {'int': 4389} |
| `unrecognizedNodeProcesses` | {'int': 4389} |
| `unrecognizedNodePssKb` | {'int': 4389} |
| `webBotAuthPssKb` | {'int': 4389} |
| `windowRouterPssKb` | {'int': 4389} |
| `xfcePanelPssKb` | {'int': 4389} |
| `xvfbPssKb` | {'int': 4389} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1001} |
| `kind` | {'str': 1001} |
| `source` | {'str': 1001} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4389 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
