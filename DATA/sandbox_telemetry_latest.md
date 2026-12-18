# sandbox_telemetry_parse — 2026-12-18 12:48:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5812667 lines=12607
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5669 |
| `process_role_sample` | 5669 |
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
| `chromeBrowserPssKb` | {'int': 5669} |
| `chromeGpuPssKb` | {'int': 5669} |
| `chromeOtherPssKb` | {'int': 5669} |
| `chromeProcesses` | {'int': 5669} |
| `chromeProfiles` | {'int': 5669} |
| `chromeRendererMaxPssKb` | {'int': 5669} |
| `chromeRendererPssKb` | {'int': 5669} |
| `chromeRenderers` | {'int': 5669} |
| `chromeTabs` | {'int': 5669} |
| `chromeTabsProbedProfiles` | {'int': 5669} |
| `chromeUtilityPssKb` | {'int': 5669} |
| `desktopPssKb` | {'int': 5669} |
| `hostPssKb` | {'int': 5669} |
| `kind` | {'str': 5669} |
| `memAvailableKb` | {'int': 5669} |
| `memTotalKb` | {'int': 5669} |
| `otherPssKb` | {'int': 5669} |
| `processes` | {'int': 5669} |
| `pssFallbackProcesses` | {'int': 5669} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5669} |
| `boundedLogPssKb` | {'int': 5669} |
| `boxNodeOtherPssKb` | {'int': 5669} |
| `cookiePersistPssKb` | {'int': 5669} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5669} |
| `execDaemonWindowProcesses` | {'int': 5669} |
| `execDaemonWindowPssKb` | {'int': 5669} |
| `kind` | {'str': 5669} |
| `playwrightServerPssKb` | {'int': 5669} |
| `playwrightWorkerPssKb` | {'int': 5669} |
| `sandHostPssKb` | {'int': 5669} |
| `sessionSyncPssKb` | {'int': 5669} |
| `supervisorPssKb` | {'int': 5669} |
| `uaGovernorPssKb` | {'int': 5669} |
| `unrecognizedNodeProcesses` | {'int': 5669} |
| `unrecognizedNodePssKb` | {'int': 5669} |
| `webBotAuthPssKb` | {'int': 5669} |
| `windowRouterPssKb` | {'int': 5669} |
| `xfcePanelPssKb` | {'int': 5669} |
| `xvfbPssKb` | {'int': 5669} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1259} |
| `kind` | {'str': 1259} |
| `source` | {'str': 1259} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5669 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
