# sandbox_telemetry_parse — 2026-12-15 11:38:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2549348 lines=5597
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2487 |
| `process_role_sample` | 2487 |
| `store_fuse_start` | 615 |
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
| `chromeBrowserPssKb` | {'int': 2487} |
| `chromeGpuPssKb` | {'int': 2487} |
| `chromeOtherPssKb` | {'int': 2487} |
| `chromeProcesses` | {'int': 2487} |
| `chromeProfiles` | {'int': 2487} |
| `chromeRendererMaxPssKb` | {'int': 2487} |
| `chromeRendererPssKb` | {'int': 2487} |
| `chromeRenderers` | {'int': 2487} |
| `chromeTabs` | {'int': 2487} |
| `chromeTabsProbedProfiles` | {'int': 2487} |
| `chromeUtilityPssKb` | {'int': 2487} |
| `desktopPssKb` | {'int': 2487} |
| `hostPssKb` | {'int': 2487} |
| `kind` | {'str': 2487} |
| `memAvailableKb` | {'int': 2487} |
| `memTotalKb` | {'int': 2487} |
| `otherPssKb` | {'int': 2487} |
| `processes` | {'int': 2487} |
| `pssFallbackProcesses` | {'int': 2487} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2487} |
| `boundedLogPssKb` | {'int': 2487} |
| `boxNodeOtherPssKb` | {'int': 2487} |
| `cookiePersistPssKb` | {'int': 2487} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2487} |
| `execDaemonWindowProcesses` | {'int': 2487} |
| `execDaemonWindowPssKb` | {'int': 2487} |
| `kind` | {'str': 2487} |
| `playwrightServerPssKb` | {'int': 2487} |
| `playwrightWorkerPssKb` | {'int': 2487} |
| `sandHostPssKb` | {'int': 2487} |
| `sessionSyncPssKb` | {'int': 2487} |
| `supervisorPssKb` | {'int': 2487} |
| `uaGovernorPssKb` | {'int': 2487} |
| `unrecognizedNodeProcesses` | {'int': 2487} |
| `unrecognizedNodePssKb` | {'int': 2487} |
| `webBotAuthPssKb` | {'int': 2487} |
| `windowRouterPssKb` | {'int': 2487} |
| `xfcePanelPssKb` | {'int': 2487} |
| `xvfbPssKb` | {'int': 2487} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 615} |
| `kind` | {'str': 615} |
| `source` | {'str': 615} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2487 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
