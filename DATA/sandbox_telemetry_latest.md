# sandbox_telemetry_parse — 2026-12-17 23:05:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5208978 lines=11310
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5078 |
| `process_role_sample` | 5078 |
| `store_fuse_start` | 1144 |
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
| `chromeBrowserPssKb` | {'int': 5078} |
| `chromeGpuPssKb` | {'int': 5078} |
| `chromeOtherPssKb` | {'int': 5078} |
| `chromeProcesses` | {'int': 5078} |
| `chromeProfiles` | {'int': 5078} |
| `chromeRendererMaxPssKb` | {'int': 5078} |
| `chromeRendererPssKb` | {'int': 5078} |
| `chromeRenderers` | {'int': 5078} |
| `chromeTabs` | {'int': 5078} |
| `chromeTabsProbedProfiles` | {'int': 5078} |
| `chromeUtilityPssKb` | {'int': 5078} |
| `desktopPssKb` | {'int': 5078} |
| `hostPssKb` | {'int': 5078} |
| `kind` | {'str': 5078} |
| `memAvailableKb` | {'int': 5078} |
| `memTotalKb` | {'int': 5078} |
| `otherPssKb` | {'int': 5078} |
| `processes` | {'int': 5078} |
| `pssFallbackProcesses` | {'int': 5078} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5078} |
| `boundedLogPssKb` | {'int': 5078} |
| `boxNodeOtherPssKb` | {'int': 5078} |
| `cookiePersistPssKb` | {'int': 5078} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5078} |
| `execDaemonWindowProcesses` | {'int': 5078} |
| `execDaemonWindowPssKb` | {'int': 5078} |
| `kind` | {'str': 5078} |
| `playwrightServerPssKb` | {'int': 5078} |
| `playwrightWorkerPssKb` | {'int': 5078} |
| `sandHostPssKb` | {'int': 5078} |
| `sessionSyncPssKb` | {'int': 5078} |
| `supervisorPssKb` | {'int': 5078} |
| `uaGovernorPssKb` | {'int': 5078} |
| `unrecognizedNodeProcesses` | {'int': 5078} |
| `unrecognizedNodePssKb` | {'int': 5078} |
| `webBotAuthPssKb` | {'int': 5078} |
| `windowRouterPssKb` | {'int': 5078} |
| `xfcePanelPssKb` | {'int': 5078} |
| `xvfbPssKb` | {'int': 5078} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1144} |
| `kind` | {'str': 1144} |
| `source` | {'str': 1144} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5078 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
