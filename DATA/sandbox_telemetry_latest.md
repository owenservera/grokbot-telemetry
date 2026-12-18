# sandbox_telemetry_parse — 2026-12-18 03:05:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5383837 lines=11683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5249 |
| `process_role_sample` | 5249 |
| `store_fuse_start` | 1175 |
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
| `chromeBrowserPssKb` | {'int': 5249} |
| `chromeGpuPssKb` | {'int': 5249} |
| `chromeOtherPssKb` | {'int': 5249} |
| `chromeProcesses` | {'int': 5249} |
| `chromeProfiles` | {'int': 5249} |
| `chromeRendererMaxPssKb` | {'int': 5249} |
| `chromeRendererPssKb` | {'int': 5249} |
| `chromeRenderers` | {'int': 5249} |
| `chromeTabs` | {'int': 5249} |
| `chromeTabsProbedProfiles` | {'int': 5249} |
| `chromeUtilityPssKb` | {'int': 5249} |
| `desktopPssKb` | {'int': 5249} |
| `hostPssKb` | {'int': 5249} |
| `kind` | {'str': 5249} |
| `memAvailableKb` | {'int': 5249} |
| `memTotalKb` | {'int': 5249} |
| `otherPssKb` | {'int': 5249} |
| `processes` | {'int': 5249} |
| `pssFallbackProcesses` | {'int': 5249} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5249} |
| `boundedLogPssKb` | {'int': 5249} |
| `boxNodeOtherPssKb` | {'int': 5249} |
| `cookiePersistPssKb` | {'int': 5249} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5249} |
| `execDaemonWindowProcesses` | {'int': 5249} |
| `execDaemonWindowPssKb` | {'int': 5249} |
| `kind` | {'str': 5249} |
| `playwrightServerPssKb` | {'int': 5249} |
| `playwrightWorkerPssKb` | {'int': 5249} |
| `sandHostPssKb` | {'int': 5249} |
| `sessionSyncPssKb` | {'int': 5249} |
| `supervisorPssKb` | {'int': 5249} |
| `uaGovernorPssKb` | {'int': 5249} |
| `unrecognizedNodeProcesses` | {'int': 5249} |
| `unrecognizedNodePssKb` | {'int': 5249} |
| `webBotAuthPssKb` | {'int': 5249} |
| `windowRouterPssKb` | {'int': 5249} |
| `xfcePanelPssKb` | {'int': 5249} |
| `xvfbPssKb` | {'int': 5249} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1175} |
| `kind` | {'str': 1175} |
| `source` | {'str': 1175} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5249 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
