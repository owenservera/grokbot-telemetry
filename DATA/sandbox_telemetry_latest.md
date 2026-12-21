# sandbox_telemetry_parse — 2026-12-21 15:34:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6676148 lines=14483
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6513 |
| `process_role_sample` | 6513 |
| `store_fuse_start` | 1445 |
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
| `chromeBrowserPssKb` | {'int': 6513} |
| `chromeGpuPssKb` | {'int': 6513} |
| `chromeOtherPssKb` | {'int': 6513} |
| `chromeProcesses` | {'int': 6513} |
| `chromeProfiles` | {'int': 6513} |
| `chromeRendererMaxPssKb` | {'int': 6513} |
| `chromeRendererPssKb` | {'int': 6513} |
| `chromeRenderers` | {'int': 6513} |
| `chromeTabs` | {'int': 6513} |
| `chromeTabsProbedProfiles` | {'int': 6513} |
| `chromeUtilityPssKb` | {'int': 6513} |
| `desktopPssKb` | {'int': 6513} |
| `hostPssKb` | {'int': 6513} |
| `kind` | {'str': 6513} |
| `memAvailableKb` | {'int': 6513} |
| `memTotalKb` | {'int': 6513} |
| `otherPssKb` | {'int': 6513} |
| `processes` | {'int': 6513} |
| `pssFallbackProcesses` | {'int': 6513} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6513} |
| `boundedLogPssKb` | {'int': 6513} |
| `boxNodeOtherPssKb` | {'int': 6513} |
| `cookiePersistPssKb` | {'int': 6513} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6513} |
| `execDaemonWindowProcesses` | {'int': 6513} |
| `execDaemonWindowPssKb` | {'int': 6513} |
| `kind` | {'str': 6513} |
| `playwrightServerPssKb` | {'int': 6513} |
| `playwrightWorkerPssKb` | {'int': 6513} |
| `sandHostPssKb` | {'int': 6513} |
| `sessionSyncPssKb` | {'int': 6513} |
| `supervisorPssKb` | {'int': 6513} |
| `uaGovernorPssKb` | {'int': 6513} |
| `unrecognizedNodeProcesses` | {'int': 6513} |
| `unrecognizedNodePssKb` | {'int': 6513} |
| `webBotAuthPssKb` | {'int': 6513} |
| `windowRouterPssKb` | {'int': 6513} |
| `xfcePanelPssKb` | {'int': 6513} |
| `xvfbPssKb` | {'int': 6513} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1445} |
| `kind` | {'str': 1445} |
| `source` | {'str': 1445} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6513 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
