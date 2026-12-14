# sandbox_telemetry_parse — 2026-12-14 23:21:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2021153 lines=4450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1973 |
| `process_role_sample` | 1973 |
| `store_fuse_start` | 496 |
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
| `chromeBrowserPssKb` | {'int': 1973} |
| `chromeGpuPssKb` | {'int': 1973} |
| `chromeOtherPssKb` | {'int': 1973} |
| `chromeProcesses` | {'int': 1973} |
| `chromeProfiles` | {'int': 1973} |
| `chromeRendererMaxPssKb` | {'int': 1973} |
| `chromeRendererPssKb` | {'int': 1973} |
| `chromeRenderers` | {'int': 1973} |
| `chromeTabs` | {'int': 1973} |
| `chromeTabsProbedProfiles` | {'int': 1973} |
| `chromeUtilityPssKb` | {'int': 1973} |
| `desktopPssKb` | {'int': 1973} |
| `hostPssKb` | {'int': 1973} |
| `kind` | {'str': 1973} |
| `memAvailableKb` | {'int': 1973} |
| `memTotalKb` | {'int': 1973} |
| `otherPssKb` | {'int': 1973} |
| `processes` | {'int': 1973} |
| `pssFallbackProcesses` | {'int': 1973} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1973} |
| `boundedLogPssKb` | {'int': 1973} |
| `boxNodeOtherPssKb` | {'int': 1973} |
| `cookiePersistPssKb` | {'int': 1973} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1973} |
| `execDaemonWindowProcesses` | {'int': 1973} |
| `execDaemonWindowPssKb` | {'int': 1973} |
| `kind` | {'str': 1973} |
| `playwrightServerPssKb` | {'int': 1973} |
| `playwrightWorkerPssKb` | {'int': 1973} |
| `sandHostPssKb` | {'int': 1973} |
| `sessionSyncPssKb` | {'int': 1973} |
| `supervisorPssKb` | {'int': 1973} |
| `uaGovernorPssKb` | {'int': 1973} |
| `unrecognizedNodeProcesses` | {'int': 1973} |
| `unrecognizedNodePssKb` | {'int': 1973} |
| `webBotAuthPssKb` | {'int': 1973} |
| `windowRouterPssKb` | {'int': 1973} |
| `xfcePanelPssKb` | {'int': 1973} |
| `xvfbPssKb` | {'int': 1973} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 496} |
| `kind` | {'str': 496} |
| `source` | {'str': 496} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1973 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
