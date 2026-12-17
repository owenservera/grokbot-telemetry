# sandbox_telemetry_parse — 2026-12-17 09:02:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4578514 lines=9952
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4464 |
| `process_role_sample` | 4464 |
| `store_fuse_start` | 1014 |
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
| `chromeBrowserPssKb` | {'int': 4464} |
| `chromeGpuPssKb` | {'int': 4464} |
| `chromeOtherPssKb` | {'int': 4464} |
| `chromeProcesses` | {'int': 4464} |
| `chromeProfiles` | {'int': 4464} |
| `chromeRendererMaxPssKb` | {'int': 4464} |
| `chromeRendererPssKb` | {'int': 4464} |
| `chromeRenderers` | {'int': 4464} |
| `chromeTabs` | {'int': 4464} |
| `chromeTabsProbedProfiles` | {'int': 4464} |
| `chromeUtilityPssKb` | {'int': 4464} |
| `desktopPssKb` | {'int': 4464} |
| `hostPssKb` | {'int': 4464} |
| `kind` | {'str': 4464} |
| `memAvailableKb` | {'int': 4464} |
| `memTotalKb` | {'int': 4464} |
| `otherPssKb` | {'int': 4464} |
| `processes` | {'int': 4464} |
| `pssFallbackProcesses` | {'int': 4464} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4464} |
| `boundedLogPssKb` | {'int': 4464} |
| `boxNodeOtherPssKb` | {'int': 4464} |
| `cookiePersistPssKb` | {'int': 4464} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4464} |
| `execDaemonWindowProcesses` | {'int': 4464} |
| `execDaemonWindowPssKb` | {'int': 4464} |
| `kind` | {'str': 4464} |
| `playwrightServerPssKb` | {'int': 4464} |
| `playwrightWorkerPssKb` | {'int': 4464} |
| `sandHostPssKb` | {'int': 4464} |
| `sessionSyncPssKb` | {'int': 4464} |
| `supervisorPssKb` | {'int': 4464} |
| `uaGovernorPssKb` | {'int': 4464} |
| `unrecognizedNodeProcesses` | {'int': 4464} |
| `unrecognizedNodePssKb` | {'int': 4464} |
| `webBotAuthPssKb` | {'int': 4464} |
| `windowRouterPssKb` | {'int': 4464} |
| `xfcePanelPssKb` | {'int': 4464} |
| `xvfbPssKb` | {'int': 4464} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1014} |
| `kind` | {'str': 1014} |
| `source` | {'str': 1014} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4464 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
