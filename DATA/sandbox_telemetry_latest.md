# sandbox_telemetry_parse — 2026-12-21 22:48:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6991345 lines=15158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6822 |
| `process_role_sample` | 6822 |
| `store_fuse_start` | 1502 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6822} |
| `chromeGpuPssKb` | {'int': 6822} |
| `chromeOtherPssKb` | {'int': 6822} |
| `chromeProcesses` | {'int': 6822} |
| `chromeProfiles` | {'int': 6822} |
| `chromeRendererMaxPssKb` | {'int': 6822} |
| `chromeRendererPssKb` | {'int': 6822} |
| `chromeRenderers` | {'int': 6822} |
| `chromeTabs` | {'int': 6822} |
| `chromeTabsProbedProfiles` | {'int': 6822} |
| `chromeUtilityPssKb` | {'int': 6822} |
| `desktopPssKb` | {'int': 6822} |
| `hostPssKb` | {'int': 6822} |
| `kind` | {'str': 6822} |
| `memAvailableKb` | {'int': 6822} |
| `memTotalKb` | {'int': 6822} |
| `otherPssKb` | {'int': 6822} |
| `processes` | {'int': 6822} |
| `pssFallbackProcesses` | {'int': 6822} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6822} |
| `boundedLogPssKb` | {'int': 6822} |
| `boxNodeOtherPssKb` | {'int': 6822} |
| `cookiePersistPssKb` | {'int': 6822} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6822} |
| `execDaemonWindowProcesses` | {'int': 6822} |
| `execDaemonWindowPssKb` | {'int': 6822} |
| `kind` | {'str': 6822} |
| `playwrightServerPssKb` | {'int': 6822} |
| `playwrightWorkerPssKb` | {'int': 6822} |
| `sandHostPssKb` | {'int': 6822} |
| `sessionSyncPssKb` | {'int': 6822} |
| `supervisorPssKb` | {'int': 6822} |
| `uaGovernorPssKb` | {'int': 6822} |
| `unrecognizedNodeProcesses` | {'int': 6822} |
| `unrecognizedNodePssKb` | {'int': 6822} |
| `webBotAuthPssKb` | {'int': 6822} |
| `windowRouterPssKb` | {'int': 6822} |
| `xfcePanelPssKb` | {'int': 6822} |
| `xvfbPssKb` | {'int': 6822} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1502} |
| `kind` | {'str': 1502} |
| `source` | {'str': 1502} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6822 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
