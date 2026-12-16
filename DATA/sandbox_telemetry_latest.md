# sandbox_telemetry_parse — 2026-12-16 19:10:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3932150 lines=8568
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3834 |
| `process_role_sample` | 3834 |
| `store_fuse_start` | 890 |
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
| `chromeBrowserPssKb` | {'int': 3834} |
| `chromeGpuPssKb` | {'int': 3834} |
| `chromeOtherPssKb` | {'int': 3834} |
| `chromeProcesses` | {'int': 3834} |
| `chromeProfiles` | {'int': 3834} |
| `chromeRendererMaxPssKb` | {'int': 3834} |
| `chromeRendererPssKb` | {'int': 3834} |
| `chromeRenderers` | {'int': 3834} |
| `chromeTabs` | {'int': 3834} |
| `chromeTabsProbedProfiles` | {'int': 3834} |
| `chromeUtilityPssKb` | {'int': 3834} |
| `desktopPssKb` | {'int': 3834} |
| `hostPssKb` | {'int': 3834} |
| `kind` | {'str': 3834} |
| `memAvailableKb` | {'int': 3834} |
| `memTotalKb` | {'int': 3834} |
| `otherPssKb` | {'int': 3834} |
| `processes` | {'int': 3834} |
| `pssFallbackProcesses` | {'int': 3834} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3834} |
| `boundedLogPssKb` | {'int': 3834} |
| `boxNodeOtherPssKb` | {'int': 3834} |
| `cookiePersistPssKb` | {'int': 3834} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3834} |
| `execDaemonWindowProcesses` | {'int': 3834} |
| `execDaemonWindowPssKb` | {'int': 3834} |
| `kind` | {'str': 3834} |
| `playwrightServerPssKb` | {'int': 3834} |
| `playwrightWorkerPssKb` | {'int': 3834} |
| `sandHostPssKb` | {'int': 3834} |
| `sessionSyncPssKb` | {'int': 3834} |
| `supervisorPssKb` | {'int': 3834} |
| `uaGovernorPssKb` | {'int': 3834} |
| `unrecognizedNodeProcesses` | {'int': 3834} |
| `unrecognizedNodePssKb` | {'int': 3834} |
| `webBotAuthPssKb` | {'int': 3834} |
| `windowRouterPssKb` | {'int': 3834} |
| `xfcePanelPssKb` | {'int': 3834} |
| `xvfbPssKb` | {'int': 3834} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 890} |
| `kind` | {'str': 890} |
| `source` | {'str': 890} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3834 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
