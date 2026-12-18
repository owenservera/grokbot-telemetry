# sandbox_telemetry_parse — 2026-12-18 19:52:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6093599 lines=13225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5943 |
| `process_role_sample` | 5943 |
| `store_fuse_start` | 1329 |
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
| `chromeBrowserPssKb` | {'int': 5943} |
| `chromeGpuPssKb` | {'int': 5943} |
| `chromeOtherPssKb` | {'int': 5943} |
| `chromeProcesses` | {'int': 5943} |
| `chromeProfiles` | {'int': 5943} |
| `chromeRendererMaxPssKb` | {'int': 5943} |
| `chromeRendererPssKb` | {'int': 5943} |
| `chromeRenderers` | {'int': 5943} |
| `chromeTabs` | {'int': 5943} |
| `chromeTabsProbedProfiles` | {'int': 5943} |
| `chromeUtilityPssKb` | {'int': 5943} |
| `desktopPssKb` | {'int': 5943} |
| `hostPssKb` | {'int': 5943} |
| `kind` | {'str': 5943} |
| `memAvailableKb` | {'int': 5943} |
| `memTotalKb` | {'int': 5943} |
| `otherPssKb` | {'int': 5943} |
| `processes` | {'int': 5943} |
| `pssFallbackProcesses` | {'int': 5943} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5943} |
| `boundedLogPssKb` | {'int': 5943} |
| `boxNodeOtherPssKb` | {'int': 5943} |
| `cookiePersistPssKb` | {'int': 5943} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5943} |
| `execDaemonWindowProcesses` | {'int': 5943} |
| `execDaemonWindowPssKb` | {'int': 5943} |
| `kind` | {'str': 5943} |
| `playwrightServerPssKb` | {'int': 5943} |
| `playwrightWorkerPssKb` | {'int': 5943} |
| `sandHostPssKb` | {'int': 5943} |
| `sessionSyncPssKb` | {'int': 5943} |
| `supervisorPssKb` | {'int': 5943} |
| `uaGovernorPssKb` | {'int': 5943} |
| `unrecognizedNodeProcesses` | {'int': 5943} |
| `unrecognizedNodePssKb` | {'int': 5943} |
| `webBotAuthPssKb` | {'int': 5943} |
| `windowRouterPssKb` | {'int': 5943} |
| `xfcePanelPssKb` | {'int': 5943} |
| `xvfbPssKb` | {'int': 5943} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1329} |
| `kind` | {'str': 1329} |
| `source` | {'str': 1329} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5943 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
