# sandbox_telemetry_parse — 2026-12-16 09:35:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3502080 lines=7657
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3414 |
| `process_role_sample` | 3414 |
| `store_fuse_start` | 819 |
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
| `chromeBrowserPssKb` | {'int': 3414} |
| `chromeGpuPssKb` | {'int': 3414} |
| `chromeOtherPssKb` | {'int': 3414} |
| `chromeProcesses` | {'int': 3414} |
| `chromeProfiles` | {'int': 3414} |
| `chromeRendererMaxPssKb` | {'int': 3414} |
| `chromeRendererPssKb` | {'int': 3414} |
| `chromeRenderers` | {'int': 3414} |
| `chromeTabs` | {'int': 3414} |
| `chromeTabsProbedProfiles` | {'int': 3414} |
| `chromeUtilityPssKb` | {'int': 3414} |
| `desktopPssKb` | {'int': 3414} |
| `hostPssKb` | {'int': 3414} |
| `kind` | {'str': 3414} |
| `memAvailableKb` | {'int': 3414} |
| `memTotalKb` | {'int': 3414} |
| `otherPssKb` | {'int': 3414} |
| `processes` | {'int': 3414} |
| `pssFallbackProcesses` | {'int': 3414} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3414} |
| `boundedLogPssKb` | {'int': 3414} |
| `boxNodeOtherPssKb` | {'int': 3414} |
| `cookiePersistPssKb` | {'int': 3414} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3414} |
| `execDaemonWindowProcesses` | {'int': 3414} |
| `execDaemonWindowPssKb` | {'int': 3414} |
| `kind` | {'str': 3414} |
| `playwrightServerPssKb` | {'int': 3414} |
| `playwrightWorkerPssKb` | {'int': 3414} |
| `sandHostPssKb` | {'int': 3414} |
| `sessionSyncPssKb` | {'int': 3414} |
| `supervisorPssKb` | {'int': 3414} |
| `uaGovernorPssKb` | {'int': 3414} |
| `unrecognizedNodeProcesses` | {'int': 3414} |
| `unrecognizedNodePssKb` | {'int': 3414} |
| `webBotAuthPssKb` | {'int': 3414} |
| `windowRouterPssKb` | {'int': 3414} |
| `xfcePanelPssKb` | {'int': 3414} |
| `xvfbPssKb` | {'int': 3414} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 819} |
| `kind` | {'str': 819} |
| `source` | {'str': 819} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3414 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
