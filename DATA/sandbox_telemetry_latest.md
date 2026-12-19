# sandbox_telemetry_parse — 2026-12-19 01:49:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6351945 lines=13783
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6196 |
| `process_role_sample` | 6196 |
| `store_fuse_start` | 1381 |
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
| `chromeBrowserPssKb` | {'int': 6196} |
| `chromeGpuPssKb` | {'int': 6196} |
| `chromeOtherPssKb` | {'int': 6196} |
| `chromeProcesses` | {'int': 6196} |
| `chromeProfiles` | {'int': 6196} |
| `chromeRendererMaxPssKb` | {'int': 6196} |
| `chromeRendererPssKb` | {'int': 6196} |
| `chromeRenderers` | {'int': 6196} |
| `chromeTabs` | {'int': 6196} |
| `chromeTabsProbedProfiles` | {'int': 6196} |
| `chromeUtilityPssKb` | {'int': 6196} |
| `desktopPssKb` | {'int': 6196} |
| `hostPssKb` | {'int': 6196} |
| `kind` | {'str': 6196} |
| `memAvailableKb` | {'int': 6196} |
| `memTotalKb` | {'int': 6196} |
| `otherPssKb` | {'int': 6196} |
| `processes` | {'int': 6196} |
| `pssFallbackProcesses` | {'int': 6196} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6196} |
| `boundedLogPssKb` | {'int': 6196} |
| `boxNodeOtherPssKb` | {'int': 6196} |
| `cookiePersistPssKb` | {'int': 6196} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6196} |
| `execDaemonWindowProcesses` | {'int': 6196} |
| `execDaemonWindowPssKb` | {'int': 6196} |
| `kind` | {'str': 6196} |
| `playwrightServerPssKb` | {'int': 6196} |
| `playwrightWorkerPssKb` | {'int': 6196} |
| `sandHostPssKb` | {'int': 6196} |
| `sessionSyncPssKb` | {'int': 6196} |
| `supervisorPssKb` | {'int': 6196} |
| `uaGovernorPssKb` | {'int': 6196} |
| `unrecognizedNodeProcesses` | {'int': 6196} |
| `unrecognizedNodePssKb` | {'int': 6196} |
| `webBotAuthPssKb` | {'int': 6196} |
| `windowRouterPssKb` | {'int': 6196} |
| `xfcePanelPssKb` | {'int': 6196} |
| `xvfbPssKb` | {'int': 6196} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1381} |
| `kind` | {'str': 1381} |
| `source` | {'str': 1381} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6196 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
