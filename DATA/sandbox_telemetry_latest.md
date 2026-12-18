# sandbox_telemetry_parse — 2026-12-18 08:02:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5603294 lines=12156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5464 |
| `process_role_sample` | 5464 |
| `store_fuse_start` | 1218 |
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
| `chromeBrowserPssKb` | {'int': 5464} |
| `chromeGpuPssKb` | {'int': 5464} |
| `chromeOtherPssKb` | {'int': 5464} |
| `chromeProcesses` | {'int': 5464} |
| `chromeProfiles` | {'int': 5464} |
| `chromeRendererMaxPssKb` | {'int': 5464} |
| `chromeRendererPssKb` | {'int': 5464} |
| `chromeRenderers` | {'int': 5464} |
| `chromeTabs` | {'int': 5464} |
| `chromeTabsProbedProfiles` | {'int': 5464} |
| `chromeUtilityPssKb` | {'int': 5464} |
| `desktopPssKb` | {'int': 5464} |
| `hostPssKb` | {'int': 5464} |
| `kind` | {'str': 5464} |
| `memAvailableKb` | {'int': 5464} |
| `memTotalKb` | {'int': 5464} |
| `otherPssKb` | {'int': 5464} |
| `processes` | {'int': 5464} |
| `pssFallbackProcesses` | {'int': 5464} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5464} |
| `boundedLogPssKb` | {'int': 5464} |
| `boxNodeOtherPssKb` | {'int': 5464} |
| `cookiePersistPssKb` | {'int': 5464} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5464} |
| `execDaemonWindowProcesses` | {'int': 5464} |
| `execDaemonWindowPssKb` | {'int': 5464} |
| `kind` | {'str': 5464} |
| `playwrightServerPssKb` | {'int': 5464} |
| `playwrightWorkerPssKb` | {'int': 5464} |
| `sandHostPssKb` | {'int': 5464} |
| `sessionSyncPssKb` | {'int': 5464} |
| `supervisorPssKb` | {'int': 5464} |
| `uaGovernorPssKb` | {'int': 5464} |
| `unrecognizedNodeProcesses` | {'int': 5464} |
| `unrecognizedNodePssKb` | {'int': 5464} |
| `webBotAuthPssKb` | {'int': 5464} |
| `windowRouterPssKb` | {'int': 5464} |
| `xfcePanelPssKb` | {'int': 5464} |
| `xvfbPssKb` | {'int': 5464} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1218} |
| `kind` | {'str': 1218} |
| `source` | {'str': 1218} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5464 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
