# sandbox_telemetry_parse — 2026-12-16 13:24:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3658124 lines=7992
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3566 |
| `process_role_sample` | 3566 |
| `store_fuse_start` | 850 |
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
| `chromeBrowserPssKb` | {'int': 3566} |
| `chromeGpuPssKb` | {'int': 3566} |
| `chromeOtherPssKb` | {'int': 3566} |
| `chromeProcesses` | {'int': 3566} |
| `chromeProfiles` | {'int': 3566} |
| `chromeRendererMaxPssKb` | {'int': 3566} |
| `chromeRendererPssKb` | {'int': 3566} |
| `chromeRenderers` | {'int': 3566} |
| `chromeTabs` | {'int': 3566} |
| `chromeTabsProbedProfiles` | {'int': 3566} |
| `chromeUtilityPssKb` | {'int': 3566} |
| `desktopPssKb` | {'int': 3566} |
| `hostPssKb` | {'int': 3566} |
| `kind` | {'str': 3566} |
| `memAvailableKb` | {'int': 3566} |
| `memTotalKb` | {'int': 3566} |
| `otherPssKb` | {'int': 3566} |
| `processes` | {'int': 3566} |
| `pssFallbackProcesses` | {'int': 3566} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3566} |
| `boundedLogPssKb` | {'int': 3566} |
| `boxNodeOtherPssKb` | {'int': 3566} |
| `cookiePersistPssKb` | {'int': 3566} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3566} |
| `execDaemonWindowProcesses` | {'int': 3566} |
| `execDaemonWindowPssKb` | {'int': 3566} |
| `kind` | {'str': 3566} |
| `playwrightServerPssKb` | {'int': 3566} |
| `playwrightWorkerPssKb` | {'int': 3566} |
| `sandHostPssKb` | {'int': 3566} |
| `sessionSyncPssKb` | {'int': 3566} |
| `supervisorPssKb` | {'int': 3566} |
| `uaGovernorPssKb` | {'int': 3566} |
| `unrecognizedNodeProcesses` | {'int': 3566} |
| `unrecognizedNodePssKb` | {'int': 3566} |
| `webBotAuthPssKb` | {'int': 3566} |
| `windowRouterPssKb` | {'int': 3566} |
| `xfcePanelPssKb` | {'int': 3566} |
| `xvfbPssKb` | {'int': 3566} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 850} |
| `kind` | {'str': 850} |
| `source` | {'str': 850} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3566 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
