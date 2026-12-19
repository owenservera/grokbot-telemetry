# sandbox_telemetry_parse — 2026-12-19 02:19:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6373292 lines=13828
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6217 |
| `process_role_sample` | 6217 |
| `store_fuse_start` | 1384 |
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
| `chromeBrowserPssKb` | {'int': 6217} |
| `chromeGpuPssKb` | {'int': 6217} |
| `chromeOtherPssKb` | {'int': 6217} |
| `chromeProcesses` | {'int': 6217} |
| `chromeProfiles` | {'int': 6217} |
| `chromeRendererMaxPssKb` | {'int': 6217} |
| `chromeRendererPssKb` | {'int': 6217} |
| `chromeRenderers` | {'int': 6217} |
| `chromeTabs` | {'int': 6217} |
| `chromeTabsProbedProfiles` | {'int': 6217} |
| `chromeUtilityPssKb` | {'int': 6217} |
| `desktopPssKb` | {'int': 6217} |
| `hostPssKb` | {'int': 6217} |
| `kind` | {'str': 6217} |
| `memAvailableKb` | {'int': 6217} |
| `memTotalKb` | {'int': 6217} |
| `otherPssKb` | {'int': 6217} |
| `processes` | {'int': 6217} |
| `pssFallbackProcesses` | {'int': 6217} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6217} |
| `boundedLogPssKb` | {'int': 6217} |
| `boxNodeOtherPssKb` | {'int': 6217} |
| `cookiePersistPssKb` | {'int': 6217} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6217} |
| `execDaemonWindowProcesses` | {'int': 6217} |
| `execDaemonWindowPssKb` | {'int': 6217} |
| `kind` | {'str': 6217} |
| `playwrightServerPssKb` | {'int': 6217} |
| `playwrightWorkerPssKb` | {'int': 6217} |
| `sandHostPssKb` | {'int': 6217} |
| `sessionSyncPssKb` | {'int': 6217} |
| `supervisorPssKb` | {'int': 6217} |
| `uaGovernorPssKb` | {'int': 6217} |
| `unrecognizedNodeProcesses` | {'int': 6217} |
| `unrecognizedNodePssKb` | {'int': 6217} |
| `webBotAuthPssKb` | {'int': 6217} |
| `windowRouterPssKb` | {'int': 6217} |
| `xfcePanelPssKb` | {'int': 6217} |
| `xvfbPssKb` | {'int': 6217} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1384} |
| `kind` | {'str': 1384} |
| `source` | {'str': 1384} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6217 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
