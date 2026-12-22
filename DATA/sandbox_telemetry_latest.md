# sandbox_telemetry_parse — 2026-12-22 05:51:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7294905 lines=15817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7119 |
| `process_role_sample` | 7119 |
| `store_fuse_start` | 1567 |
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
| `chromeBrowserPssKb` | {'int': 7119} |
| `chromeGpuPssKb` | {'int': 7119} |
| `chromeOtherPssKb` | {'int': 7119} |
| `chromeProcesses` | {'int': 7119} |
| `chromeProfiles` | {'int': 7119} |
| `chromeRendererMaxPssKb` | {'int': 7119} |
| `chromeRendererPssKb` | {'int': 7119} |
| `chromeRenderers` | {'int': 7119} |
| `chromeTabs` | {'int': 7119} |
| `chromeTabsProbedProfiles` | {'int': 7119} |
| `chromeUtilityPssKb` | {'int': 7119} |
| `desktopPssKb` | {'int': 7119} |
| `hostPssKb` | {'int': 7119} |
| `kind` | {'str': 7119} |
| `memAvailableKb` | {'int': 7119} |
| `memTotalKb` | {'int': 7119} |
| `otherPssKb` | {'int': 7119} |
| `processes` | {'int': 7119} |
| `pssFallbackProcesses` | {'int': 7119} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7119} |
| `boundedLogPssKb` | {'int': 7119} |
| `boxNodeOtherPssKb` | {'int': 7119} |
| `cookiePersistPssKb` | {'int': 7119} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7119} |
| `execDaemonWindowProcesses` | {'int': 7119} |
| `execDaemonWindowPssKb` | {'int': 7119} |
| `kind` | {'str': 7119} |
| `playwrightServerPssKb` | {'int': 7119} |
| `playwrightWorkerPssKb` | {'int': 7119} |
| `sandHostPssKb` | {'int': 7119} |
| `sessionSyncPssKb` | {'int': 7119} |
| `supervisorPssKb` | {'int': 7119} |
| `uaGovernorPssKb` | {'int': 7119} |
| `unrecognizedNodeProcesses` | {'int': 7119} |
| `unrecognizedNodePssKb` | {'int': 7119} |
| `webBotAuthPssKb` | {'int': 7119} |
| `windowRouterPssKb` | {'int': 7119} |
| `xfcePanelPssKb` | {'int': 7119} |
| `xvfbPssKb` | {'int': 7119} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1567} |
| `kind` | {'str': 1567} |
| `source` | {'str': 1567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7119 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
