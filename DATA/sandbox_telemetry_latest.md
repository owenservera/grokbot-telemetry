# sandbox_telemetry_parse — 2026-12-18 03:34:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5408351 lines=11736
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5273 |
| `process_role_sample` | 5273 |
| `store_fuse_start` | 1180 |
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
| `chromeBrowserPssKb` | {'int': 5273} |
| `chromeGpuPssKb` | {'int': 5273} |
| `chromeOtherPssKb` | {'int': 5273} |
| `chromeProcesses` | {'int': 5273} |
| `chromeProfiles` | {'int': 5273} |
| `chromeRendererMaxPssKb` | {'int': 5273} |
| `chromeRendererPssKb` | {'int': 5273} |
| `chromeRenderers` | {'int': 5273} |
| `chromeTabs` | {'int': 5273} |
| `chromeTabsProbedProfiles` | {'int': 5273} |
| `chromeUtilityPssKb` | {'int': 5273} |
| `desktopPssKb` | {'int': 5273} |
| `hostPssKb` | {'int': 5273} |
| `kind` | {'str': 5273} |
| `memAvailableKb` | {'int': 5273} |
| `memTotalKb` | {'int': 5273} |
| `otherPssKb` | {'int': 5273} |
| `processes` | {'int': 5273} |
| `pssFallbackProcesses` | {'int': 5273} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5273} |
| `boundedLogPssKb` | {'int': 5273} |
| `boxNodeOtherPssKb` | {'int': 5273} |
| `cookiePersistPssKb` | {'int': 5273} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5273} |
| `execDaemonWindowProcesses` | {'int': 5273} |
| `execDaemonWindowPssKb` | {'int': 5273} |
| `kind` | {'str': 5273} |
| `playwrightServerPssKb` | {'int': 5273} |
| `playwrightWorkerPssKb` | {'int': 5273} |
| `sandHostPssKb` | {'int': 5273} |
| `sessionSyncPssKb` | {'int': 5273} |
| `supervisorPssKb` | {'int': 5273} |
| `uaGovernorPssKb` | {'int': 5273} |
| `unrecognizedNodeProcesses` | {'int': 5273} |
| `unrecognizedNodePssKb` | {'int': 5273} |
| `webBotAuthPssKb` | {'int': 5273} |
| `windowRouterPssKb` | {'int': 5273} |
| `xfcePanelPssKb` | {'int': 5273} |
| `xvfbPssKb` | {'int': 5273} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1180} |
| `kind` | {'str': 1180} |
| `source` | {'str': 1180} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5273 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
