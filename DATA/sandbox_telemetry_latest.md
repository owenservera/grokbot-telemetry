# sandbox_telemetry_parse — 2026-12-17 20:17:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5087669 lines=11047
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4960 |
| `process_role_sample` | 4960 |
| `store_fuse_start` | 1117 |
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
| `chromeBrowserPssKb` | {'int': 4960} |
| `chromeGpuPssKb` | {'int': 4960} |
| `chromeOtherPssKb` | {'int': 4960} |
| `chromeProcesses` | {'int': 4960} |
| `chromeProfiles` | {'int': 4960} |
| `chromeRendererMaxPssKb` | {'int': 4960} |
| `chromeRendererPssKb` | {'int': 4960} |
| `chromeRenderers` | {'int': 4960} |
| `chromeTabs` | {'int': 4960} |
| `chromeTabsProbedProfiles` | {'int': 4960} |
| `chromeUtilityPssKb` | {'int': 4960} |
| `desktopPssKb` | {'int': 4960} |
| `hostPssKb` | {'int': 4960} |
| `kind` | {'str': 4960} |
| `memAvailableKb` | {'int': 4960} |
| `memTotalKb` | {'int': 4960} |
| `otherPssKb` | {'int': 4960} |
| `processes` | {'int': 4960} |
| `pssFallbackProcesses` | {'int': 4960} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4960} |
| `boundedLogPssKb` | {'int': 4960} |
| `boxNodeOtherPssKb` | {'int': 4960} |
| `cookiePersistPssKb` | {'int': 4960} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4960} |
| `execDaemonWindowProcesses` | {'int': 4960} |
| `execDaemonWindowPssKb` | {'int': 4960} |
| `kind` | {'str': 4960} |
| `playwrightServerPssKb` | {'int': 4960} |
| `playwrightWorkerPssKb` | {'int': 4960} |
| `sandHostPssKb` | {'int': 4960} |
| `sessionSyncPssKb` | {'int': 4960} |
| `supervisorPssKb` | {'int': 4960} |
| `uaGovernorPssKb` | {'int': 4960} |
| `unrecognizedNodeProcesses` | {'int': 4960} |
| `unrecognizedNodePssKb` | {'int': 4960} |
| `webBotAuthPssKb` | {'int': 4960} |
| `windowRouterPssKb` | {'int': 4960} |
| `xfcePanelPssKb` | {'int': 4960} |
| `xvfbPssKb` | {'int': 4960} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1117} |
| `kind` | {'str': 1117} |
| `source` | {'str': 1117} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4960 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
