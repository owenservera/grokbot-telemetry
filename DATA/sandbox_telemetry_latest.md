# sandbox_telemetry_parse — 2026-12-16 11:35:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3585973 lines=7834
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3496 |
| `process_role_sample` | 3496 |
| `store_fuse_start` | 832 |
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
| `chromeBrowserPssKb` | {'int': 3496} |
| `chromeGpuPssKb` | {'int': 3496} |
| `chromeOtherPssKb` | {'int': 3496} |
| `chromeProcesses` | {'int': 3496} |
| `chromeProfiles` | {'int': 3496} |
| `chromeRendererMaxPssKb` | {'int': 3496} |
| `chromeRendererPssKb` | {'int': 3496} |
| `chromeRenderers` | {'int': 3496} |
| `chromeTabs` | {'int': 3496} |
| `chromeTabsProbedProfiles` | {'int': 3496} |
| `chromeUtilityPssKb` | {'int': 3496} |
| `desktopPssKb` | {'int': 3496} |
| `hostPssKb` | {'int': 3496} |
| `kind` | {'str': 3496} |
| `memAvailableKb` | {'int': 3496} |
| `memTotalKb` | {'int': 3496} |
| `otherPssKb` | {'int': 3496} |
| `processes` | {'int': 3496} |
| `pssFallbackProcesses` | {'int': 3496} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3496} |
| `boundedLogPssKb` | {'int': 3496} |
| `boxNodeOtherPssKb` | {'int': 3496} |
| `cookiePersistPssKb` | {'int': 3496} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3496} |
| `execDaemonWindowProcesses` | {'int': 3496} |
| `execDaemonWindowPssKb` | {'int': 3496} |
| `kind` | {'str': 3496} |
| `playwrightServerPssKb` | {'int': 3496} |
| `playwrightWorkerPssKb` | {'int': 3496} |
| `sandHostPssKb` | {'int': 3496} |
| `sessionSyncPssKb` | {'int': 3496} |
| `supervisorPssKb` | {'int': 3496} |
| `uaGovernorPssKb` | {'int': 3496} |
| `unrecognizedNodeProcesses` | {'int': 3496} |
| `unrecognizedNodePssKb` | {'int': 3496} |
| `webBotAuthPssKb` | {'int': 3496} |
| `windowRouterPssKb` | {'int': 3496} |
| `xfcePanelPssKb` | {'int': 3496} |
| `xvfbPssKb` | {'int': 3496} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 832} |
| `kind` | {'str': 832} |
| `source` | {'str': 832} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3496 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
