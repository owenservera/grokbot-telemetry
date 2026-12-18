# sandbox_telemetry_parse — 2026-12-18 02:53:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5372621 lines=11659
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5238 |
| `process_role_sample` | 5238 |
| `store_fuse_start` | 1173 |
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
| `chromeBrowserPssKb` | {'int': 5238} |
| `chromeGpuPssKb` | {'int': 5238} |
| `chromeOtherPssKb` | {'int': 5238} |
| `chromeProcesses` | {'int': 5238} |
| `chromeProfiles` | {'int': 5238} |
| `chromeRendererMaxPssKb` | {'int': 5238} |
| `chromeRendererPssKb` | {'int': 5238} |
| `chromeRenderers` | {'int': 5238} |
| `chromeTabs` | {'int': 5238} |
| `chromeTabsProbedProfiles` | {'int': 5238} |
| `chromeUtilityPssKb` | {'int': 5238} |
| `desktopPssKb` | {'int': 5238} |
| `hostPssKb` | {'int': 5238} |
| `kind` | {'str': 5238} |
| `memAvailableKb` | {'int': 5238} |
| `memTotalKb` | {'int': 5238} |
| `otherPssKb` | {'int': 5238} |
| `processes` | {'int': 5238} |
| `pssFallbackProcesses` | {'int': 5238} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5238} |
| `boundedLogPssKb` | {'int': 5238} |
| `boxNodeOtherPssKb` | {'int': 5238} |
| `cookiePersistPssKb` | {'int': 5238} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5238} |
| `execDaemonWindowProcesses` | {'int': 5238} |
| `execDaemonWindowPssKb` | {'int': 5238} |
| `kind` | {'str': 5238} |
| `playwrightServerPssKb` | {'int': 5238} |
| `playwrightWorkerPssKb` | {'int': 5238} |
| `sandHostPssKb` | {'int': 5238} |
| `sessionSyncPssKb` | {'int': 5238} |
| `supervisorPssKb` | {'int': 5238} |
| `uaGovernorPssKb` | {'int': 5238} |
| `unrecognizedNodeProcesses` | {'int': 5238} |
| `unrecognizedNodePssKb` | {'int': 5238} |
| `webBotAuthPssKb` | {'int': 5238} |
| `windowRouterPssKb` | {'int': 5238} |
| `xfcePanelPssKb` | {'int': 5238} |
| `xvfbPssKb` | {'int': 5238} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1173} |
| `kind` | {'str': 1173} |
| `source` | {'str': 1173} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5238 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
