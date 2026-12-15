# sandbox_telemetry_parse — 2026-12-15 07:56:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2391712 lines=5250
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2334 |
| `process_role_sample` | 2334 |
| `store_fuse_start` | 574 |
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
| `chromeBrowserPssKb` | {'int': 2334} |
| `chromeGpuPssKb` | {'int': 2334} |
| `chromeOtherPssKb` | {'int': 2334} |
| `chromeProcesses` | {'int': 2334} |
| `chromeProfiles` | {'int': 2334} |
| `chromeRendererMaxPssKb` | {'int': 2334} |
| `chromeRendererPssKb` | {'int': 2334} |
| `chromeRenderers` | {'int': 2334} |
| `chromeTabs` | {'int': 2334} |
| `chromeTabsProbedProfiles` | {'int': 2334} |
| `chromeUtilityPssKb` | {'int': 2334} |
| `desktopPssKb` | {'int': 2334} |
| `hostPssKb` | {'int': 2334} |
| `kind` | {'str': 2334} |
| `memAvailableKb` | {'int': 2334} |
| `memTotalKb` | {'int': 2334} |
| `otherPssKb` | {'int': 2334} |
| `processes` | {'int': 2334} |
| `pssFallbackProcesses` | {'int': 2334} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2334} |
| `boundedLogPssKb` | {'int': 2334} |
| `boxNodeOtherPssKb` | {'int': 2334} |
| `cookiePersistPssKb` | {'int': 2334} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2334} |
| `execDaemonWindowProcesses` | {'int': 2334} |
| `execDaemonWindowPssKb` | {'int': 2334} |
| `kind` | {'str': 2334} |
| `playwrightServerPssKb` | {'int': 2334} |
| `playwrightWorkerPssKb` | {'int': 2334} |
| `sandHostPssKb` | {'int': 2334} |
| `sessionSyncPssKb` | {'int': 2334} |
| `supervisorPssKb` | {'int': 2334} |
| `uaGovernorPssKb` | {'int': 2334} |
| `unrecognizedNodeProcesses` | {'int': 2334} |
| `unrecognizedNodePssKb` | {'int': 2334} |
| `webBotAuthPssKb` | {'int': 2334} |
| `windowRouterPssKb` | {'int': 2334} |
| `xfcePanelPssKb` | {'int': 2334} |
| `xvfbPssKb` | {'int': 2334} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 574} |
| `kind` | {'str': 574} |
| `source` | {'str': 574} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2334 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
