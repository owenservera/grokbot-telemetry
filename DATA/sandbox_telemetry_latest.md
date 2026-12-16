# sandbox_telemetry_parse — 2026-12-16 08:59:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3478523 lines=7607
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3391 |
| `process_role_sample` | 3391 |
| `store_fuse_start` | 815 |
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
| `chromeBrowserPssKb` | {'int': 3391} |
| `chromeGpuPssKb` | {'int': 3391} |
| `chromeOtherPssKb` | {'int': 3391} |
| `chromeProcesses` | {'int': 3391} |
| `chromeProfiles` | {'int': 3391} |
| `chromeRendererMaxPssKb` | {'int': 3391} |
| `chromeRendererPssKb` | {'int': 3391} |
| `chromeRenderers` | {'int': 3391} |
| `chromeTabs` | {'int': 3391} |
| `chromeTabsProbedProfiles` | {'int': 3391} |
| `chromeUtilityPssKb` | {'int': 3391} |
| `desktopPssKb` | {'int': 3391} |
| `hostPssKb` | {'int': 3391} |
| `kind` | {'str': 3391} |
| `memAvailableKb` | {'int': 3391} |
| `memTotalKb` | {'int': 3391} |
| `otherPssKb` | {'int': 3391} |
| `processes` | {'int': 3391} |
| `pssFallbackProcesses` | {'int': 3391} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3391} |
| `boundedLogPssKb` | {'int': 3391} |
| `boxNodeOtherPssKb` | {'int': 3391} |
| `cookiePersistPssKb` | {'int': 3391} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3391} |
| `execDaemonWindowProcesses` | {'int': 3391} |
| `execDaemonWindowPssKb` | {'int': 3391} |
| `kind` | {'str': 3391} |
| `playwrightServerPssKb` | {'int': 3391} |
| `playwrightWorkerPssKb` | {'int': 3391} |
| `sandHostPssKb` | {'int': 3391} |
| `sessionSyncPssKb` | {'int': 3391} |
| `supervisorPssKb` | {'int': 3391} |
| `uaGovernorPssKb` | {'int': 3391} |
| `unrecognizedNodeProcesses` | {'int': 3391} |
| `unrecognizedNodePssKb` | {'int': 3391} |
| `webBotAuthPssKb` | {'int': 3391} |
| `windowRouterPssKb` | {'int': 3391} |
| `xfcePanelPssKb` | {'int': 3391} |
| `xvfbPssKb` | {'int': 3391} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 815} |
| `kind` | {'str': 815} |
| `source` | {'str': 815} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3391 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
