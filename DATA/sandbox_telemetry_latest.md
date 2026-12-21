# sandbox_telemetry_parse — 2026-12-21 02:20:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6587262 lines=14295
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6426 |
| `process_role_sample` | 6426 |
| `store_fuse_start` | 1431 |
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
| `chromeBrowserPssKb` | {'int': 6426} |
| `chromeGpuPssKb` | {'int': 6426} |
| `chromeOtherPssKb` | {'int': 6426} |
| `chromeProcesses` | {'int': 6426} |
| `chromeProfiles` | {'int': 6426} |
| `chromeRendererMaxPssKb` | {'int': 6426} |
| `chromeRendererPssKb` | {'int': 6426} |
| `chromeRenderers` | {'int': 6426} |
| `chromeTabs` | {'int': 6426} |
| `chromeTabsProbedProfiles` | {'int': 6426} |
| `chromeUtilityPssKb` | {'int': 6426} |
| `desktopPssKb` | {'int': 6426} |
| `hostPssKb` | {'int': 6426} |
| `kind` | {'str': 6426} |
| `memAvailableKb` | {'int': 6426} |
| `memTotalKb` | {'int': 6426} |
| `otherPssKb` | {'int': 6426} |
| `processes` | {'int': 6426} |
| `pssFallbackProcesses` | {'int': 6426} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6426} |
| `boundedLogPssKb` | {'int': 6426} |
| `boxNodeOtherPssKb` | {'int': 6426} |
| `cookiePersistPssKb` | {'int': 6426} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6426} |
| `execDaemonWindowProcesses` | {'int': 6426} |
| `execDaemonWindowPssKb` | {'int': 6426} |
| `kind` | {'str': 6426} |
| `playwrightServerPssKb` | {'int': 6426} |
| `playwrightWorkerPssKb` | {'int': 6426} |
| `sandHostPssKb` | {'int': 6426} |
| `sessionSyncPssKb` | {'int': 6426} |
| `supervisorPssKb` | {'int': 6426} |
| `uaGovernorPssKb` | {'int': 6426} |
| `unrecognizedNodeProcesses` | {'int': 6426} |
| `unrecognizedNodePssKb` | {'int': 6426} |
| `webBotAuthPssKb` | {'int': 6426} |
| `windowRouterPssKb` | {'int': 6426} |
| `xfcePanelPssKb` | {'int': 6426} |
| `xvfbPssKb` | {'int': 6426} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1431} |
| `kind` | {'str': 1431} |
| `source` | {'str': 1431} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6426 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
