# sandbox_telemetry_parse — 2026-12-18 10:21:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5708164 lines=12379
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5567 |
| `process_role_sample` | 5567 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5567} |
| `chromeGpuPssKb` | {'int': 5567} |
| `chromeOtherPssKb` | {'int': 5567} |
| `chromeProcesses` | {'int': 5567} |
| `chromeProfiles` | {'int': 5567} |
| `chromeRendererMaxPssKb` | {'int': 5567} |
| `chromeRendererPssKb` | {'int': 5567} |
| `chromeRenderers` | {'int': 5567} |
| `chromeTabs` | {'int': 5567} |
| `chromeTabsProbedProfiles` | {'int': 5567} |
| `chromeUtilityPssKb` | {'int': 5567} |
| `desktopPssKb` | {'int': 5567} |
| `hostPssKb` | {'int': 5567} |
| `kind` | {'str': 5567} |
| `memAvailableKb` | {'int': 5567} |
| `memTotalKb` | {'int': 5567} |
| `otherPssKb` | {'int': 5567} |
| `processes` | {'int': 5567} |
| `pssFallbackProcesses` | {'int': 5567} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5567} |
| `boundedLogPssKb` | {'int': 5567} |
| `boxNodeOtherPssKb` | {'int': 5567} |
| `cookiePersistPssKb` | {'int': 5567} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5567} |
| `execDaemonWindowProcesses` | {'int': 5567} |
| `execDaemonWindowPssKb` | {'int': 5567} |
| `kind` | {'str': 5567} |
| `playwrightServerPssKb` | {'int': 5567} |
| `playwrightWorkerPssKb` | {'int': 5567} |
| `sandHostPssKb` | {'int': 5567} |
| `sessionSyncPssKb` | {'int': 5567} |
| `supervisorPssKb` | {'int': 5567} |
| `uaGovernorPssKb` | {'int': 5567} |
| `unrecognizedNodeProcesses` | {'int': 5567} |
| `unrecognizedNodePssKb` | {'int': 5567} |
| `webBotAuthPssKb` | {'int': 5567} |
| `windowRouterPssKb` | {'int': 5567} |
| `xfcePanelPssKb` | {'int': 5567} |
| `xvfbPssKb` | {'int': 5567} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5567 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
