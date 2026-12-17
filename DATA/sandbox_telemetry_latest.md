# sandbox_telemetry_parse — 2026-12-17 22:24:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5183175 lines=11253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5053 |
| `process_role_sample` | 5053 |
| `store_fuse_start` | 1137 |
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
| `chromeBrowserPssKb` | {'int': 5053} |
| `chromeGpuPssKb` | {'int': 5053} |
| `chromeOtherPssKb` | {'int': 5053} |
| `chromeProcesses` | {'int': 5053} |
| `chromeProfiles` | {'int': 5053} |
| `chromeRendererMaxPssKb` | {'int': 5053} |
| `chromeRendererPssKb` | {'int': 5053} |
| `chromeRenderers` | {'int': 5053} |
| `chromeTabs` | {'int': 5053} |
| `chromeTabsProbedProfiles` | {'int': 5053} |
| `chromeUtilityPssKb` | {'int': 5053} |
| `desktopPssKb` | {'int': 5053} |
| `hostPssKb` | {'int': 5053} |
| `kind` | {'str': 5053} |
| `memAvailableKb` | {'int': 5053} |
| `memTotalKb` | {'int': 5053} |
| `otherPssKb` | {'int': 5053} |
| `processes` | {'int': 5053} |
| `pssFallbackProcesses` | {'int': 5053} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5053} |
| `boundedLogPssKb` | {'int': 5053} |
| `boxNodeOtherPssKb` | {'int': 5053} |
| `cookiePersistPssKb` | {'int': 5053} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5053} |
| `execDaemonWindowProcesses` | {'int': 5053} |
| `execDaemonWindowPssKb` | {'int': 5053} |
| `kind` | {'str': 5053} |
| `playwrightServerPssKb` | {'int': 5053} |
| `playwrightWorkerPssKb` | {'int': 5053} |
| `sandHostPssKb` | {'int': 5053} |
| `sessionSyncPssKb` | {'int': 5053} |
| `supervisorPssKb` | {'int': 5053} |
| `uaGovernorPssKb` | {'int': 5053} |
| `unrecognizedNodeProcesses` | {'int': 5053} |
| `unrecognizedNodePssKb` | {'int': 5053} |
| `webBotAuthPssKb` | {'int': 5053} |
| `windowRouterPssKb` | {'int': 5053} |
| `xfcePanelPssKb` | {'int': 5053} |
| `xvfbPssKb` | {'int': 5053} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1137} |
| `kind` | {'str': 1137} |
| `source` | {'str': 1137} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5053 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
