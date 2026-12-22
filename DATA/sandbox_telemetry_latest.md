# sandbox_telemetry_parse — 2026-12-22 11:02:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7493759 lines=16255
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7312 |
| `process_role_sample` | 7312 |
| `store_fuse_start` | 1619 |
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
| `chromeBrowserPssKb` | {'int': 7312} |
| `chromeGpuPssKb` | {'int': 7312} |
| `chromeOtherPssKb` | {'int': 7312} |
| `chromeProcesses` | {'int': 7312} |
| `chromeProfiles` | {'int': 7312} |
| `chromeRendererMaxPssKb` | {'int': 7312} |
| `chromeRendererPssKb` | {'int': 7312} |
| `chromeRenderers` | {'int': 7312} |
| `chromeTabs` | {'int': 7312} |
| `chromeTabsProbedProfiles` | {'int': 7312} |
| `chromeUtilityPssKb` | {'int': 7312} |
| `desktopPssKb` | {'int': 7312} |
| `hostPssKb` | {'int': 7312} |
| `kind` | {'str': 7312} |
| `memAvailableKb` | {'int': 7312} |
| `memTotalKb` | {'int': 7312} |
| `otherPssKb` | {'int': 7312} |
| `processes` | {'int': 7312} |
| `pssFallbackProcesses` | {'int': 7312} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7312} |
| `boundedLogPssKb` | {'int': 7312} |
| `boxNodeOtherPssKb` | {'int': 7312} |
| `cookiePersistPssKb` | {'int': 7312} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7312} |
| `execDaemonWindowProcesses` | {'int': 7312} |
| `execDaemonWindowPssKb` | {'int': 7312} |
| `kind` | {'str': 7312} |
| `playwrightServerPssKb` | {'int': 7312} |
| `playwrightWorkerPssKb` | {'int': 7312} |
| `sandHostPssKb` | {'int': 7312} |
| `sessionSyncPssKb` | {'int': 7312} |
| `supervisorPssKb` | {'int': 7312} |
| `uaGovernorPssKb` | {'int': 7312} |
| `unrecognizedNodeProcesses` | {'int': 7312} |
| `unrecognizedNodePssKb` | {'int': 7312} |
| `webBotAuthPssKb` | {'int': 7312} |
| `windowRouterPssKb` | {'int': 7312} |
| `xfcePanelPssKb` | {'int': 7312} |
| `xvfbPssKb` | {'int': 7312} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1619} |
| `kind` | {'str': 1619} |
| `source` | {'str': 1619} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7312 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
