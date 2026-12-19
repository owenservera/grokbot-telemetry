# sandbox_telemetry_parse — 2026-12-19 01:59:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6356042 lines=13792
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6200 |
| `process_role_sample` | 6200 |
| `store_fuse_start` | 1382 |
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
| `chromeBrowserPssKb` | {'int': 6200} |
| `chromeGpuPssKb` | {'int': 6200} |
| `chromeOtherPssKb` | {'int': 6200} |
| `chromeProcesses` | {'int': 6200} |
| `chromeProfiles` | {'int': 6200} |
| `chromeRendererMaxPssKb` | {'int': 6200} |
| `chromeRendererPssKb` | {'int': 6200} |
| `chromeRenderers` | {'int': 6200} |
| `chromeTabs` | {'int': 6200} |
| `chromeTabsProbedProfiles` | {'int': 6200} |
| `chromeUtilityPssKb` | {'int': 6200} |
| `desktopPssKb` | {'int': 6200} |
| `hostPssKb` | {'int': 6200} |
| `kind` | {'str': 6200} |
| `memAvailableKb` | {'int': 6200} |
| `memTotalKb` | {'int': 6200} |
| `otherPssKb` | {'int': 6200} |
| `processes` | {'int': 6200} |
| `pssFallbackProcesses` | {'int': 6200} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6200} |
| `boundedLogPssKb` | {'int': 6200} |
| `boxNodeOtherPssKb` | {'int': 6200} |
| `cookiePersistPssKb` | {'int': 6200} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6200} |
| `execDaemonWindowProcesses` | {'int': 6200} |
| `execDaemonWindowPssKb` | {'int': 6200} |
| `kind` | {'str': 6200} |
| `playwrightServerPssKb` | {'int': 6200} |
| `playwrightWorkerPssKb` | {'int': 6200} |
| `sandHostPssKb` | {'int': 6200} |
| `sessionSyncPssKb` | {'int': 6200} |
| `supervisorPssKb` | {'int': 6200} |
| `uaGovernorPssKb` | {'int': 6200} |
| `unrecognizedNodeProcesses` | {'int': 6200} |
| `unrecognizedNodePssKb` | {'int': 6200} |
| `webBotAuthPssKb` | {'int': 6200} |
| `windowRouterPssKb` | {'int': 6200} |
| `xfcePanelPssKb` | {'int': 6200} |
| `xvfbPssKb` | {'int': 6200} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1382} |
| `kind` | {'str': 1382} |
| `source` | {'str': 1382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6200 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
