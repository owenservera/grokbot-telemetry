# sandbox_telemetry_parse — 2026-12-15 08:32:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2417495 lines=5307
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2359 |
| `process_role_sample` | 2359 |
| `store_fuse_start` | 581 |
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
| `chromeBrowserPssKb` | {'int': 2359} |
| `chromeGpuPssKb` | {'int': 2359} |
| `chromeOtherPssKb` | {'int': 2359} |
| `chromeProcesses` | {'int': 2359} |
| `chromeProfiles` | {'int': 2359} |
| `chromeRendererMaxPssKb` | {'int': 2359} |
| `chromeRendererPssKb` | {'int': 2359} |
| `chromeRenderers` | {'int': 2359} |
| `chromeTabs` | {'int': 2359} |
| `chromeTabsProbedProfiles` | {'int': 2359} |
| `chromeUtilityPssKb` | {'int': 2359} |
| `desktopPssKb` | {'int': 2359} |
| `hostPssKb` | {'int': 2359} |
| `kind` | {'str': 2359} |
| `memAvailableKb` | {'int': 2359} |
| `memTotalKb` | {'int': 2359} |
| `otherPssKb` | {'int': 2359} |
| `processes` | {'int': 2359} |
| `pssFallbackProcesses` | {'int': 2359} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2359} |
| `boundedLogPssKb` | {'int': 2359} |
| `boxNodeOtherPssKb` | {'int': 2359} |
| `cookiePersistPssKb` | {'int': 2359} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2359} |
| `execDaemonWindowProcesses` | {'int': 2359} |
| `execDaemonWindowPssKb` | {'int': 2359} |
| `kind` | {'str': 2359} |
| `playwrightServerPssKb` | {'int': 2359} |
| `playwrightWorkerPssKb` | {'int': 2359} |
| `sandHostPssKb` | {'int': 2359} |
| `sessionSyncPssKb` | {'int': 2359} |
| `supervisorPssKb` | {'int': 2359} |
| `uaGovernorPssKb` | {'int': 2359} |
| `unrecognizedNodeProcesses` | {'int': 2359} |
| `unrecognizedNodePssKb` | {'int': 2359} |
| `webBotAuthPssKb` | {'int': 2359} |
| `windowRouterPssKb` | {'int': 2359} |
| `xfcePanelPssKb` | {'int': 2359} |
| `xvfbPssKb` | {'int': 2359} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 581} |
| `kind` | {'str': 581} |
| `source` | {'str': 581} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2359 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
