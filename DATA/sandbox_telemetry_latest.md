# sandbox_telemetry_parse — 2026-12-15 08:56:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2433018 lines=5342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2374 |
| `process_role_sample` | 2374 |
| `store_fuse_start` | 586 |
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
| `chromeBrowserPssKb` | {'int': 2374} |
| `chromeGpuPssKb` | {'int': 2374} |
| `chromeOtherPssKb` | {'int': 2374} |
| `chromeProcesses` | {'int': 2374} |
| `chromeProfiles` | {'int': 2374} |
| `chromeRendererMaxPssKb` | {'int': 2374} |
| `chromeRendererPssKb` | {'int': 2374} |
| `chromeRenderers` | {'int': 2374} |
| `chromeTabs` | {'int': 2374} |
| `chromeTabsProbedProfiles` | {'int': 2374} |
| `chromeUtilityPssKb` | {'int': 2374} |
| `desktopPssKb` | {'int': 2374} |
| `hostPssKb` | {'int': 2374} |
| `kind` | {'str': 2374} |
| `memAvailableKb` | {'int': 2374} |
| `memTotalKb` | {'int': 2374} |
| `otherPssKb` | {'int': 2374} |
| `processes` | {'int': 2374} |
| `pssFallbackProcesses` | {'int': 2374} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2374} |
| `boundedLogPssKb` | {'int': 2374} |
| `boxNodeOtherPssKb` | {'int': 2374} |
| `cookiePersistPssKb` | {'int': 2374} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2374} |
| `execDaemonWindowProcesses` | {'int': 2374} |
| `execDaemonWindowPssKb` | {'int': 2374} |
| `kind` | {'str': 2374} |
| `playwrightServerPssKb` | {'int': 2374} |
| `playwrightWorkerPssKb` | {'int': 2374} |
| `sandHostPssKb` | {'int': 2374} |
| `sessionSyncPssKb` | {'int': 2374} |
| `supervisorPssKb` | {'int': 2374} |
| `uaGovernorPssKb` | {'int': 2374} |
| `unrecognizedNodeProcesses` | {'int': 2374} |
| `unrecognizedNodePssKb` | {'int': 2374} |
| `webBotAuthPssKb` | {'int': 2374} |
| `windowRouterPssKb` | {'int': 2374} |
| `xfcePanelPssKb` | {'int': 2374} |
| `xvfbPssKb` | {'int': 2374} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 586} |
| `kind` | {'str': 586} |
| `source` | {'str': 586} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2374 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
