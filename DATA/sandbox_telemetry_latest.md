# sandbox_telemetry_parse — 2026-12-18 12:46:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5810655 lines=12603
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5667 |
| `process_role_sample` | 5667 |
| `store_fuse_start` | 1259 |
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
| `chromeBrowserPssKb` | {'int': 5667} |
| `chromeGpuPssKb` | {'int': 5667} |
| `chromeOtherPssKb` | {'int': 5667} |
| `chromeProcesses` | {'int': 5667} |
| `chromeProfiles` | {'int': 5667} |
| `chromeRendererMaxPssKb` | {'int': 5667} |
| `chromeRendererPssKb` | {'int': 5667} |
| `chromeRenderers` | {'int': 5667} |
| `chromeTabs` | {'int': 5667} |
| `chromeTabsProbedProfiles` | {'int': 5667} |
| `chromeUtilityPssKb` | {'int': 5667} |
| `desktopPssKb` | {'int': 5667} |
| `hostPssKb` | {'int': 5667} |
| `kind` | {'str': 5667} |
| `memAvailableKb` | {'int': 5667} |
| `memTotalKb` | {'int': 5667} |
| `otherPssKb` | {'int': 5667} |
| `processes` | {'int': 5667} |
| `pssFallbackProcesses` | {'int': 5667} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5667} |
| `boundedLogPssKb` | {'int': 5667} |
| `boxNodeOtherPssKb` | {'int': 5667} |
| `cookiePersistPssKb` | {'int': 5667} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5667} |
| `execDaemonWindowProcesses` | {'int': 5667} |
| `execDaemonWindowPssKb` | {'int': 5667} |
| `kind` | {'str': 5667} |
| `playwrightServerPssKb` | {'int': 5667} |
| `playwrightWorkerPssKb` | {'int': 5667} |
| `sandHostPssKb` | {'int': 5667} |
| `sessionSyncPssKb` | {'int': 5667} |
| `supervisorPssKb` | {'int': 5667} |
| `uaGovernorPssKb` | {'int': 5667} |
| `unrecognizedNodeProcesses` | {'int': 5667} |
| `unrecognizedNodePssKb` | {'int': 5667} |
| `webBotAuthPssKb` | {'int': 5667} |
| `windowRouterPssKb` | {'int': 5667} |
| `xfcePanelPssKb` | {'int': 5667} |
| `xvfbPssKb` | {'int': 5667} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1259} |
| `kind` | {'str': 1259} |
| `source` | {'str': 1259} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5667 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
