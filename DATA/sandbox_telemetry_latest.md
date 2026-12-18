# sandbox_telemetry_parse — 2026-12-18 21:40:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6169152 lines=13388
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6017 |
| `process_role_sample` | 6017 |
| `store_fuse_start` | 1344 |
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
| `chromeBrowserPssKb` | {'int': 6017} |
| `chromeGpuPssKb` | {'int': 6017} |
| `chromeOtherPssKb` | {'int': 6017} |
| `chromeProcesses` | {'int': 6017} |
| `chromeProfiles` | {'int': 6017} |
| `chromeRendererMaxPssKb` | {'int': 6017} |
| `chromeRendererPssKb` | {'int': 6017} |
| `chromeRenderers` | {'int': 6017} |
| `chromeTabs` | {'int': 6017} |
| `chromeTabsProbedProfiles` | {'int': 6017} |
| `chromeUtilityPssKb` | {'int': 6017} |
| `desktopPssKb` | {'int': 6017} |
| `hostPssKb` | {'int': 6017} |
| `kind` | {'str': 6017} |
| `memAvailableKb` | {'int': 6017} |
| `memTotalKb` | {'int': 6017} |
| `otherPssKb` | {'int': 6017} |
| `processes` | {'int': 6017} |
| `pssFallbackProcesses` | {'int': 6017} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6017} |
| `boundedLogPssKb` | {'int': 6017} |
| `boxNodeOtherPssKb` | {'int': 6017} |
| `cookiePersistPssKb` | {'int': 6017} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6017} |
| `execDaemonWindowProcesses` | {'int': 6017} |
| `execDaemonWindowPssKb` | {'int': 6017} |
| `kind` | {'str': 6017} |
| `playwrightServerPssKb` | {'int': 6017} |
| `playwrightWorkerPssKb` | {'int': 6017} |
| `sandHostPssKb` | {'int': 6017} |
| `sessionSyncPssKb` | {'int': 6017} |
| `supervisorPssKb` | {'int': 6017} |
| `uaGovernorPssKb` | {'int': 6017} |
| `unrecognizedNodeProcesses` | {'int': 6017} |
| `unrecognizedNodePssKb` | {'int': 6017} |
| `webBotAuthPssKb` | {'int': 6017} |
| `windowRouterPssKb` | {'int': 6017} |
| `xfcePanelPssKb` | {'int': 6017} |
| `xvfbPssKb` | {'int': 6017} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1344} |
| `kind` | {'str': 1344} |
| `source` | {'str': 1344} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6017 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
