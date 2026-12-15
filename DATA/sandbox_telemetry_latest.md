# sandbox_telemetry_parse — 2026-12-15 02:25:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2160417 lines=4747
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2109 |
| `process_role_sample` | 2109 |
| `store_fuse_start` | 521 |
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
| `chromeBrowserPssKb` | {'int': 2109} |
| `chromeGpuPssKb` | {'int': 2109} |
| `chromeOtherPssKb` | {'int': 2109} |
| `chromeProcesses` | {'int': 2109} |
| `chromeProfiles` | {'int': 2109} |
| `chromeRendererMaxPssKb` | {'int': 2109} |
| `chromeRendererPssKb` | {'int': 2109} |
| `chromeRenderers` | {'int': 2109} |
| `chromeTabs` | {'int': 2109} |
| `chromeTabsProbedProfiles` | {'int': 2109} |
| `chromeUtilityPssKb` | {'int': 2109} |
| `desktopPssKb` | {'int': 2109} |
| `hostPssKb` | {'int': 2109} |
| `kind` | {'str': 2109} |
| `memAvailableKb` | {'int': 2109} |
| `memTotalKb` | {'int': 2109} |
| `otherPssKb` | {'int': 2109} |
| `processes` | {'int': 2109} |
| `pssFallbackProcesses` | {'int': 2109} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2109} |
| `boundedLogPssKb` | {'int': 2109} |
| `boxNodeOtherPssKb` | {'int': 2109} |
| `cookiePersistPssKb` | {'int': 2109} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2109} |
| `execDaemonWindowProcesses` | {'int': 2109} |
| `execDaemonWindowPssKb` | {'int': 2109} |
| `kind` | {'str': 2109} |
| `playwrightServerPssKb` | {'int': 2109} |
| `playwrightWorkerPssKb` | {'int': 2109} |
| `sandHostPssKb` | {'int': 2109} |
| `sessionSyncPssKb` | {'int': 2109} |
| `supervisorPssKb` | {'int': 2109} |
| `uaGovernorPssKb` | {'int': 2109} |
| `unrecognizedNodeProcesses` | {'int': 2109} |
| `unrecognizedNodePssKb` | {'int': 2109} |
| `webBotAuthPssKb` | {'int': 2109} |
| `windowRouterPssKb` | {'int': 2109} |
| `xfcePanelPssKb` | {'int': 2109} |
| `xvfbPssKb` | {'int': 2109} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 521} |
| `kind` | {'str': 521} |
| `source` | {'str': 521} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2109 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
