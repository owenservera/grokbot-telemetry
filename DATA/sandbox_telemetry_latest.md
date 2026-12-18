# sandbox_telemetry_parse — 2026-12-18 12:56:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5816838 lines=12617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5673 |
| `process_role_sample` | 5673 |
| `store_fuse_start` | 1261 |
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
| `chromeBrowserPssKb` | {'int': 5673} |
| `chromeGpuPssKb` | {'int': 5673} |
| `chromeOtherPssKb` | {'int': 5673} |
| `chromeProcesses` | {'int': 5673} |
| `chromeProfiles` | {'int': 5673} |
| `chromeRendererMaxPssKb` | {'int': 5673} |
| `chromeRendererPssKb` | {'int': 5673} |
| `chromeRenderers` | {'int': 5673} |
| `chromeTabs` | {'int': 5673} |
| `chromeTabsProbedProfiles` | {'int': 5673} |
| `chromeUtilityPssKb` | {'int': 5673} |
| `desktopPssKb` | {'int': 5673} |
| `hostPssKb` | {'int': 5673} |
| `kind` | {'str': 5673} |
| `memAvailableKb` | {'int': 5673} |
| `memTotalKb` | {'int': 5673} |
| `otherPssKb` | {'int': 5673} |
| `processes` | {'int': 5673} |
| `pssFallbackProcesses` | {'int': 5673} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5673} |
| `boundedLogPssKb` | {'int': 5673} |
| `boxNodeOtherPssKb` | {'int': 5673} |
| `cookiePersistPssKb` | {'int': 5673} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5673} |
| `execDaemonWindowProcesses` | {'int': 5673} |
| `execDaemonWindowPssKb` | {'int': 5673} |
| `kind` | {'str': 5673} |
| `playwrightServerPssKb` | {'int': 5673} |
| `playwrightWorkerPssKb` | {'int': 5673} |
| `sandHostPssKb` | {'int': 5673} |
| `sessionSyncPssKb` | {'int': 5673} |
| `supervisorPssKb` | {'int': 5673} |
| `uaGovernorPssKb` | {'int': 5673} |
| `unrecognizedNodeProcesses` | {'int': 5673} |
| `unrecognizedNodePssKb` | {'int': 5673} |
| `webBotAuthPssKb` | {'int': 5673} |
| `windowRouterPssKb` | {'int': 5673} |
| `xfcePanelPssKb` | {'int': 5673} |
| `xvfbPssKb` | {'int': 5673} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1261} |
| `kind` | {'str': 1261} |
| `source` | {'str': 1261} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5673 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
