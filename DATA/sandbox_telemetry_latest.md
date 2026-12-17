# sandbox_telemetry_parse — 2026-12-17 06:24:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4453441 lines=9685
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4342 |
| `process_role_sample` | 4342 |
| `store_fuse_start` | 991 |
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
| `chromeBrowserPssKb` | {'int': 4342} |
| `chromeGpuPssKb` | {'int': 4342} |
| `chromeOtherPssKb` | {'int': 4342} |
| `chromeProcesses` | {'int': 4342} |
| `chromeProfiles` | {'int': 4342} |
| `chromeRendererMaxPssKb` | {'int': 4342} |
| `chromeRendererPssKb` | {'int': 4342} |
| `chromeRenderers` | {'int': 4342} |
| `chromeTabs` | {'int': 4342} |
| `chromeTabsProbedProfiles` | {'int': 4342} |
| `chromeUtilityPssKb` | {'int': 4342} |
| `desktopPssKb` | {'int': 4342} |
| `hostPssKb` | {'int': 4342} |
| `kind` | {'str': 4342} |
| `memAvailableKb` | {'int': 4342} |
| `memTotalKb` | {'int': 4342} |
| `otherPssKb` | {'int': 4342} |
| `processes` | {'int': 4342} |
| `pssFallbackProcesses` | {'int': 4342} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4342} |
| `boundedLogPssKb` | {'int': 4342} |
| `boxNodeOtherPssKb` | {'int': 4342} |
| `cookiePersistPssKb` | {'int': 4342} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4342} |
| `execDaemonWindowProcesses` | {'int': 4342} |
| `execDaemonWindowPssKb` | {'int': 4342} |
| `kind` | {'str': 4342} |
| `playwrightServerPssKb` | {'int': 4342} |
| `playwrightWorkerPssKb` | {'int': 4342} |
| `sandHostPssKb` | {'int': 4342} |
| `sessionSyncPssKb` | {'int': 4342} |
| `supervisorPssKb` | {'int': 4342} |
| `uaGovernorPssKb` | {'int': 4342} |
| `unrecognizedNodeProcesses` | {'int': 4342} |
| `unrecognizedNodePssKb` | {'int': 4342} |
| `webBotAuthPssKb` | {'int': 4342} |
| `windowRouterPssKb` | {'int': 4342} |
| `xfcePanelPssKb` | {'int': 4342} |
| `xvfbPssKb` | {'int': 4342} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 991} |
| `kind` | {'str': 991} |
| `source` | {'str': 991} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4342 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
